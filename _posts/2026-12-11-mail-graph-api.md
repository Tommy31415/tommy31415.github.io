---
layout: post
title: Send mail using Graph Api
date: 2026-12-11
categories: GraphAPI Entra mail
---
## Send mail using Graph API 

```csharp
// OutlookWebMailService.cs
// .NET Framework 4.8, C# 7.3
//
// NuGet packages:
//   Microsoft.Identity.Client          (MSAL.NET)
//   Microsoft.Identity.Client.Broker   (WAM - Windows sign-in / SSO)
//   Newtonsoft.Json
//
// Entra app registration (already done):
//   - Platform "Mobile and desktop applications" with redirect URI
//       ms-appx-web://microsoft.aad.brokerplugin/{client-id}
//   - Delegated Microsoft Graph permission: Mail.ReadWrite (admin consent granted)
//
// Exchange (already done):
//   - Users have Send As on the department shared mailbox
//   - MessageCopyForSentAsEnabled = true on the shared mailbox
//
// Flow:
//   1. Sign the user in silently with their Windows account (WAM).
//   2. Create a draft in the USER'S mailbox with From = shared mailbox.
//   3. Add attachments (small ones directly, large ones via upload session).
//   4. Return the draft's webLink, which the app opens in the browser (Outlook on the web).
//   5. The user reviews the message and clicks Send.

using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Microsoft.Identity.Client;
using Microsoft.Identity.Client.Broker;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

namespace MyApp.Mail
{
    public sealed class DraftEmail
    {
        /// <summary>Shared mailbox address, e.g. sprzedaz@firma.pl. Null/empty = send from the user's own mailbox.</summary>
        public string FromMailbox { get; set; }
        public IList<string> To { get; set; } = new List<string>();
        public IList<string> Cc { get; set; } = new List<string>();
        public IList<string> Bcc { get; set; } = new List<string>();
        public string Subject { get; set; }
        public string HtmlBody { get; set; }
        public IList<string> AttachmentPaths { get; set; } = new List<string>();
    }

    public sealed class GraphRequestException : Exception
    {
        public int StatusCode { get; }
        public string ResponseBody { get; }

        public GraphRequestException(int statusCode, string responseBody)
            : base("Microsoft Graph request failed with HTTP " + statusCode + ": " + responseBody)
        {
            StatusCode = statusCode;
            ResponseBody = responseBody;
        }
    }

    /// <summary>
    /// Create ONE instance per application (e.g. in App.xaml.cs) and reuse it,
    /// so MSAL can reuse the signed-in account and cached tokens.
    /// </summary>
    public sealed class OutlookWebMailService
    {
        private static readonly string[] Scopes = { "Mail.ReadWrite" };
        private const string GraphBase = "https://graph.microsoft.com/v1.0";

        // Graph limit for attaching a file in a single request is 3 MB.
        private const long SmallAttachmentLimit = 3L * 1024 * 1024;

        // Upload-session chunks must be a multiple of 320 KiB and at most 60 MiB.
        private const int UploadChunkSize = 320 * 1024 * 10; // 3.125 MiB

        private static readonly HttpClient Http = new HttpClient { Timeout = TimeSpan.FromMinutes(5) };

        private readonly IPublicClientApplication _msal;

        /// <param name="clientId">Application (client) ID from Entra.</param>
        /// <param name="tenantId">Directory (tenant) ID from Entra.</param>
        /// <param name="parentWindowHandle">Returns the HWND of the main window (needed by the WAM sign-in dialog).</param>
        public OutlookWebMailService(string clientId, string tenantId, Func<IntPtr> parentWindowHandle)
        {
            _msal = PublicClientApplicationBuilder.Create(clientId)
                .WithTenantId(tenantId)
                .WithBroker(new BrokerOptions(BrokerOptions.OperatingSystems.Windows))
                .WithParentActivityOrWindow(parentWindowHandle)
                .Build();
        }

        /// <summary>
        /// Creates the draft (with attachments) and returns the Outlook on the web link to it.
        /// </summary>
        public async Task<string> CreateDraftAsync(DraftEmail email)
        {
            if (email == null) throw new ArgumentNullException(nameof(email));

            string token = await GetAccessTokenAsync();

            var message = new JObject
            {
                ["subject"] = email.Subject ?? string.Empty,
                ["body"] = new JObject
                {
                    ["contentType"] = "HTML",
                    ["content"] = email.HtmlBody ?? string.Empty
                },
                ["toRecipients"] = ToRecipients(email.To),
                ["ccRecipients"] = ToRecipients(email.Cc),
                ["bccRecipients"] = ToRecipients(email.Bcc)
            };

            // Option A: draft lives in the user's mailbox, From = shared mailbox (Send As).
            if (!string.IsNullOrWhiteSpace(email.FromMailbox))
            {
                message["from"] = ToRecipient(email.FromMailbox);
            }

            JObject draft = await SendJsonAsync(HttpMethod.Post, GraphBase + "/me/messages", message, token);

            string messageId = (string)draft["id"];
            string webLink = (string)draft["webLink"];

            foreach (string path in email.AttachmentPaths ?? Enumerable.Empty<string>())
            {
                await AddAttachmentAsync(messageId, path, token);
            }

            return webLink;
        }

        /// <summary>Opens the link in the user's default browser.</summary>
        public static void OpenInBrowser(string url)
        {
            Process.Start(new ProcessStartInfo(url) { UseShellExecute = true });
        }

        // ---------------------------------------------------------------- auth

        private async Task<string> GetAccessTokenAsync()
        {
            IEnumerable<IAccount> accounts = await _msal.GetAccountsAsync();
            IAccount account = accounts.FirstOrDefault() ?? PublicClientApplication.OperatingSystemAccount;

            try
            {
                // Normally succeeds without any UI: uses the Windows (Entra-joined) account.
                AuthenticationResult result = await _msal
                    .AcquireTokenSilent(Scopes, account)
                    .ExecuteAsync();
                return result.AccessToken;
            }
            catch (MsalUiRequiredException)
            {
                // First run, MFA, consent, password change, etc.
                AuthenticationResult result = await _msal
                    .AcquireTokenInteractive(Scopes)
                    .ExecuteAsync();
                return result.AccessToken;
            }
        }

        // ---------------------------------------------------------- attachments

        private async Task AddAttachmentAsync(string messageId, string path, string token)
        {
            var file = new FileInfo(path);
            if (!file.Exists) throw new FileNotFoundException("Attachment not found.", path);

            string attachmentsUrl = GraphBase + "/me/messages/" + Uri.EscapeDataString(messageId) + "/attachments";

            if (file.Length < SmallAttachmentLimit)
            {
                var attachment = new JObject
                {
                    ["@odata.type"] = "#microsoft.graph.fileAttachment",
                    ["name"] = file.Name,
                    ["contentBytes"] = Convert.ToBase64String(File.ReadAllBytes(file.FullName))
                };
                await SendJsonAsync(HttpMethod.Post, attachmentsUrl, attachment, token);
                return;
            }

            // Large file: upload session (up to 150 MB per attachment).
            var sessionRequest = new JObject
            {
                ["AttachmentItem"] = new JObject
                {
                    ["attachmentType"] = "file",
                    ["name"] = file.Name,
                    ["size"] = file.Length
                }
            };
            JObject session = await SendJsonAsync(
                HttpMethod.Post, attachmentsUrl + "/createUploadSession", sessionRequest, token);

            string uploadUrl = (string)session["uploadUrl"];
            var buffer = new byte[UploadChunkSize];

            using (FileStream stream = File.OpenRead(file.FullName))
            {
                long offset = 0;
                while (offset < file.Length)
                {
                    int read = await ReadChunkAsync(stream, buffer);
                    if (read == 0) break;

                    using (var request = new HttpRequestMessage(HttpMethod.Put, uploadUrl))
                    {
                        // NOTE: no Authorization header - the uploadUrl already contains the auth token.
                        request.Content = new ByteArrayContent(buffer, 0, read);
                        request.Content.Headers.ContentRange =
                            new ContentRangeHeaderValue(offset, offset + read - 1, file.Length);

                        using (HttpResponseMessage response = await Http.SendAsync(request))
                        {
                            if (!response.IsSuccessStatusCode)
                            {
                                string body = await response.Content.ReadAsStringAsync();
                                throw new GraphRequestException((int)response.StatusCode, body);
                            }
                        }
                    }

                    offset += read;
                }
            }
        }

        private static async Task<int> ReadChunkAsync(Stream stream, byte[] buffer)
        {
            int total = 0;
            while (total < buffer.Length)
            {
                int read = await stream.ReadAsync(buffer, total, buffer.Length - total);
                if (read == 0) break;
                total += read;
            }
            return total;
        }

        // -------------------------------------------------------------- helpers

        private static async Task<JObject> SendJsonAsync(HttpMethod method, string url, JObject payload, string token)
        {
            using (var request = new HttpRequestMessage(method, url))
            {
                request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
                request.Content = new StringContent(payload.ToString(Formatting.None), Encoding.UTF8, "application/json");

                using (HttpResponseMessage response = await Http.SendAsync(request))
                {
                    string body = await response.Content.ReadAsStringAsync();
                    if (!response.IsSuccessStatusCode)
                    {
                        throw new GraphRequestException((int)response.StatusCode, body);
                    }
                    return string.IsNullOrWhiteSpace(body) ? new JObject() : JObject.Parse(body);
                }
            }
        }

        private static JArray ToRecipients(IEnumerable<string> addresses)
        {
            var array = new JArray();
            if (addresses == null) return array;

            foreach (string address in addresses.Where(a => !string.IsNullOrWhiteSpace(a)))
            {
                array.Add(ToRecipient(address));
            }
            return array;
        }

        private static JObject ToRecipient(string address)
        {
            return new JObject
            {
                ["emailAddress"] = new JObject { ["address"] = address.Trim() }
            };
        }
    }
}
```

## Example of usage

```csharp
// UsageExample.cs - how to wire OutlookWebMailService into a WPF app (.NET Framework 4.8)
//
// ---------------------------------------------------------------- App.config
// <configuration>
//   <appSettings>
//     <add key="EntraClientId" value="00000000-0000-0000-0000-000000000000" />
//     <add key="EntraTenantId" value="00000000-0000-0000-0000-000000000000" />
//   </appSettings>
// </configuration>
// (Add a reference to System.Configuration for ConfigurationManager.)

using System;
using System.Collections.Generic;
using System.Configuration;
using System.Windows;
using System.Windows.Interop;
using MyApp.Mail;

namespace MyApp
{
    public partial class App : Application
    {
        /// <summary>Single shared instance for the whole application.</summary>
        public static OutlookWebMailService Mail { get; private set; }

        protected override void OnStartup(StartupEventArgs e)
        {
            base.OnStartup(e);

            Mail = new OutlookWebMailService(
                ConfigurationManager.AppSettings["EntraClientId"],
                ConfigurationManager.AppSettings["EntraTenantId"],
                () => Current.MainWindow != null
                    ? new WindowInteropHelper(Current.MainWindow).Handle
                    : IntPtr.Zero);
        }
    }

    public partial class MainWindow : Window
    {
        private async void PrepareEmailButton_Click(object sender, RoutedEventArgs e)
        {
            var button = (FrameworkElement)sender;
            button.IsEnabled = false;
            try
            {
                var email = new DraftEmail
                {
                    // Value selected by the user, e.g. from a ComboBox bound to the department mailbox list
                    FromMailbox = "sprzedaz@firma.pl",
                    To = new List<string> { "klient@example.com" },
                    Cc = new List<string>(),
                    Subject = "Raport miesięczny",
                    HtmlBody = "<p>Dzień dobry,</p><p>w załączeniu raport.</p>",
                    AttachmentPaths = new List<string> { @"C:\Temp\raport.pdf" }
                };

                string link = await App.Mail.CreateDraftAsync(email);
                OutlookWebMailService.OpenInBrowser(link);   // user reviews and clicks Send in Outlook on the web
            }
            catch (GraphRequestException ex)
            {
                MessageBox.Show(this,
                    "Could not create the email draft (HTTP " + ex.StatusCode + ").\n\n" + ex.ResponseBody,
                    "Email", MessageBoxButton.OK, MessageBoxImage.Error);
            }
            catch (Exception ex)
            {
                MessageBox.Show(this, ex.Message, "Email", MessageBoxButton.OK, MessageBoxImage.Error);
            }
            finally
            {
                button.IsEnabled = true;
            }
        }
    }
}
```







