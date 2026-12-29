---
layout: post
title: Send mail using Graph Api
date: 2026-12-11
categories: GraphAPI Entra mail
---
## Send mail using Graph API 

```csharp
// =====================================================================================
// OutlookWebMailService.cs  -  COMPLETE FILE, add it to the project as-is
// .NET Framework 4.8, C# 7.3
//
// Creates an email DRAFT through Microsoft Graph and opens it in Outlook on the web,
// where the user reviews it and clicks Send. Replaces the old Outlook Interop code.
//
//   DraftEmail.FromMailbox = null / empty      -> draft in the user's OWN mailbox (Drafts)
//   DraftEmail.FromMailbox = "dzial@firma.pl"  -> draft in the SHARED mailbox's Drafts
//
// ---------------------------------------------------------------- NuGet packages
//   Microsoft.Identity.Client
//   Microsoft.Identity.Client.Broker
//   Newtonsoft.Json
//
// ---------------------------------------------------------------- Entra app registration
//   Platform: Mobile and desktop applications
//     Redirect URI: ms-appx-web://microsoft.aad.brokerplugin/{client-id}
//   Microsoft Graph, Delegated permissions (admin consent granted):
//     Mail.ReadWrite          - drafts in the user's own mailbox
//     Mail.ReadWrite.Shared   - drafts in shared mailboxes
//
// ---------------------------------------------------------------- Exchange (per shared mailbox)
//   Full Access  - user can create drafts in the shared mailbox
//   Send As      - user can send as the shared mailbox
// =====================================================================================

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
    /// <summary>The email to prepare. Replaces the properties previously set on Outlook.MailItem.</summary>
    public sealed class DraftEmail
    {
        /// <summary>Shared mailbox address (e.g. sprzedaz@firma.pl). Null or empty = user's own mailbox.</summary>
        public string FromMailbox { get; set; }

        public IList<string> To { get; set; } = new List<string>();
        public IList<string> Cc { get; set; } = new List<string>();
        public IList<string> Bcc { get; set; } = new List<string>();
        public string Subject { get; set; }
        public string Body { get; set; }

        /// <summary>false = plain text (old BodyFormat = olFormatPlain), true = HTML.</summary>
        public bool IsHtml { get; set; }

        /// <summary>Full paths of files to attach.</summary>
        public IList<string> AttachmentPaths { get; set; } = new List<string>();
    }

    /// <summary>How to open a draft that lives in a SHARED mailbox. Set in App.config (SharedDraftLinkMode).</summary>
    public enum SharedDraftLinkMode
    {
        /// <summary>Standard compose link (the one used for the personal mailbox).</summary>
        Compose,
        /// <summary>Compose link inside the shared mailbox context: /mail/{shared}/deeplink/compose/...</summary>
        ComposeInMailbox,
        /// <summary>Graph webLink (read view; user clicks the pencil / "Continue editing").</summary>
        WebLink,
        /// <summary>Opens the shared mailbox in Outlook on the web; user opens the draft from Drafts.</summary>
        MailboxOnly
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
    /// Create ONE instance for the whole application (see App.xaml.cs) and reuse it,
    /// so the signed-in account and tokens are reused.
    /// </summary>
    public sealed class OutlookWebMailService
    {
        private static readonly string[] Scopes = { "Mail.ReadWrite", "Mail.ReadWrite.Shared" };

        private const string GraphBase = "https://graph.microsoft.com/v1.0";
        private const string OutlookWebBase = "https://outlook.office.com/mail";

        // Graph limit for adding a file in one request is 3 MB; larger files use an upload session.
        private const long SmallAttachmentLimit = 3L * 1024 * 1024;

        // Upload-session chunks must be a multiple of 320 KiB.
        private const int UploadChunkSize = 320 * 1024 * 10; // 3.125 MiB

        private static readonly HttpClient Http = new HttpClient { Timeout = TimeSpan.FromMinutes(5) };

        private readonly IPublicClientApplication _msal;
        private readonly SharedDraftLinkMode _sharedLinkMode;

        /// <param name="clientId">Application (client) ID from Entra.</param>
        /// <param name="tenantId">Directory (tenant) ID from Entra.</param>
        /// <param name="parentWindowHandle">Returns the HWND of the main window (for the sign-in dialog).</param>
        /// <param name="sharedLinkMode">How to open drafts created in a shared mailbox.</param>
        public OutlookWebMailService(
            string clientId,
            string tenantId,
            Func<IntPtr> parentWindowHandle,
            SharedDraftLinkMode sharedLinkMode = SharedDraftLinkMode.Compose)
        {
            _sharedLinkMode = sharedLinkMode;
            _msal = PublicClientApplicationBuilder.Create(clientId)
                .WithTenantId(tenantId)
                .WithBroker(new BrokerOptions(BrokerOptions.OperatingSystems.Windows))
                .WithParentActivityOrWindow(parentWindowHandle)
                .Build();
        }

        // =============================================================== PUBLIC API

        /// <summary>
        /// Creates the draft (with attachments) and opens it in Outlook on the web.
        /// Same role as the old: item = ...; item.Display(false);
        /// </summary>
        public async Task CreateAndOpenDraftAsync(DraftEmail email)
        {
            string link = await CreateDraftAsync(email);
            OpenInBrowser(link);
        }

        /// <summary>Creates the draft (with attachments) and returns the link to open it.</summary>
        public async Task<string> CreateDraftAsync(DraftEmail email)
        {
            if (email == null) throw new ArgumentNullException(nameof(email));

            string token = await GetAccessTokenAsync();
            bool isShared = !string.IsNullOrWhiteSpace(email.FromMailbox);
            string mailboxUrl = MailboxUrl(email.FromMailbox);

            var message = new JObject
            {
                ["subject"] = email.Subject ?? string.Empty,
                ["body"] = new JObject
                {
                    ["contentType"] = email.IsHtml ? "HTML" : "Text",
                    ["content"] = email.Body ?? string.Empty
                },
                ["toRecipients"] = ToRecipients(email.To),
                ["ccRecipients"] = ToRecipients(email.Cc),
                ["bccRecipients"] = ToRecipients(email.Bcc)
            };

            if (isShared)
            {
                message["from"] = ToRecipient(email.FromMailbox);
            }

            // 1. Create the draft in the selected mailbox's Drafts folder
            JObject draft = await SendJsonAsync(HttpMethod.Post, mailboxUrl + "/messages", message, token);
            string messageId = (string)draft["id"];
            string webLink = (string)draft["webLink"];

            // 2. Add attachments
            foreach (string path in email.AttachmentPaths ?? Enumerable.Empty<string>())
            {
                await AddAttachmentAsync(mailboxUrl, messageId, path, token);
            }

            // 3. Build the link that opens it in Outlook on the web
            return BuildOpenLink(email.FromMailbox, messageId, webLink);
        }

        /// <summary>
        /// Returns true if the current user can create drafts in the given shared mailbox
        /// (i.e. has Full Access). Use it to filter the mailbox list or show a clear message.
        /// </summary>
        public async Task<bool> CanUseMailboxAsync(string sharedMailbox)
        {
            if (string.IsNullOrWhiteSpace(sharedMailbox)) return true; // own mailbox

            string token = await GetAccessTokenAsync();
            using (var request = new HttpRequestMessage(HttpMethod.Get,
                MailboxUrl(sharedMailbox) + "/mailFolders/drafts?$select=id"))
            {
                request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
                using (HttpResponseMessage response = await Http.SendAsync(request))
                {
                    return response.IsSuccessStatusCode;
                }
            }
        }

        public static void OpenInBrowser(string url)
        {
            Process.Start(new ProcessStartInfo(url) { UseShellExecute = true });
        }

        // =============================================================== LINKS

        private string BuildOpenLink(string sharedMailbox, string messageId, string webLink)
        {
            string id = Uri.EscapeDataString(messageId);
            string composeQuery = "/deeplink/compose/" + id + "?ItemID=" + id + "&exvsurl=1";

            // Own mailbox: compose link opens the draft in edit mode with the Send button.
            if (string.IsNullOrWhiteSpace(sharedMailbox))
            {
                return OutlookWebBase + composeQuery;
            }

            string mailbox = Uri.EscapeDataString(sharedMailbox.Trim());
            switch (_sharedLinkMode)
            {
                case SharedDraftLinkMode.ComposeInMailbox:
                    return OutlookWebBase + "/" + mailbox + composeQuery;
                case SharedDraftLinkMode.WebLink:
                    return webLink;
                case SharedDraftLinkMode.MailboxOnly:
                    return OutlookWebBase + "/" + mailbox + "/";
                default:
                    return OutlookWebBase + composeQuery;
            }
        }

        private static string MailboxUrl(string sharedMailbox)
        {
            return string.IsNullOrWhiteSpace(sharedMailbox)
                ? GraphBase + "/me"
                : GraphBase + "/users/" + Uri.EscapeDataString(sharedMailbox.Trim());
        }

        // =============================================================== AUTH

        private async Task<string> GetAccessTokenAsync()
        {
            IEnumerable<IAccount> accounts = await _msal.GetAccountsAsync();
            IAccount account = accounts.FirstOrDefault() ?? PublicClientApplication.OperatingSystemAccount;

            try
            {
                // Normally silent: uses the Windows (Entra) account.
                AuthenticationResult result = await _msal.AcquireTokenSilent(Scopes, account).ExecuteAsync();
                return result.AccessToken;
            }
            catch (MsalUiRequiredException)
            {
                // First run, MFA, consent, password change...
                AuthenticationResult result = await _msal.AcquireTokenInteractive(Scopes).ExecuteAsync();
                return result.AccessToken;
            }
        }

        // =============================================================== ATTACHMENTS

        private async Task AddAttachmentAsync(string mailboxUrl, string messageId, string path, string token)
        {
            var file = new FileInfo(path);
            if (!file.Exists) throw new FileNotFoundException("Attachment not found.", path);

            string attachmentsUrl = mailboxUrl + "/messages/" + Uri.EscapeDataString(messageId) + "/attachments";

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

            // Large file (up to 150 MB): upload session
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
                        // No Authorization header here - uploadUrl already contains its own token.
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

        // =============================================================== HELPERS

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
// SendEmailExample.cs - shows what REPLACES the old Outlook Interop code
// in the window / view model where the email was prepared.
//
// OLD (remove):
//   var outlook = new Outlook.Application();
//   Outlook.MailItem item = (Outlook.MailItem)outlook.CreateItem(Outlook.OlItemType.olMailItem);
//   item.To = "...";
//   item.Subject = "...";
//   item.BodyFormat = Outlook.OlBodyFormat.olFormatPlain;
//   item.Body = "...";
//   item.Attachments.Add(path);
//   item.Display(false);
//
// NEW: build a DraftEmail and call App.Mail.CreateAndOpenDraftAsync (below).

using System;
using System.Collections.Generic;
using System.Windows;
using MyApp.Mail;

namespace MyApp
{
    public partial class MainWindow : Window
    {
        // Example: button click handler. Note "async void" - correct for WPF event handlers.
        private async void PrepareEmailButton_Click(object sender, RoutedEventArgs e)
        {
            var button = (FrameworkElement)sender;
            button.IsEnabled = false;
            try
            {
                var email = new DraftEmail
                {
                    // Shared mailbox selected by the user (e.g. ComboBox), or null for own mailbox
                    FromMailbox = "sprzedaz@firma.pl",

                    To = new List<string> { "klient@example.com" },
                    Cc = new List<string>(),
                    Subject = "Raport miesięczny",
                    Body = "Dzień dobry,\r\n\r\nw załączeniu raport.\r\n\r\nPozdrawiam",
                    IsHtml = false,                     // = old olFormatPlain
                    AttachmentPaths = new List<string> { @"C:\Temp\raport.pdf" }
                };

                // Optional: clear message if the user has no Full Access to the shared mailbox
                if (!await App.Mail.CanUseMailboxAsync(email.FromMailbox))
                {
                    MessageBox.Show(this,
                        "You don't have access to mailbox " + email.FromMailbox + ". Please contact IT.",
                        "Email", MessageBoxButton.OK, MessageBoxImage.Warning);
                    return;
                }

                // = old item.Display(false): creates the draft and opens it in Outlook on the web
                await App.Mail.CreateAndOpenDraftAsync(email);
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







