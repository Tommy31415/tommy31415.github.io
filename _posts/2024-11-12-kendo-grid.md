---
layout: post
title: Kendo Grid filtering
date: 2024-11-12
categories: agnaular kendo grid
---

Kendo UI for Angular Grid 4.x has no built-in multi-checkbox filter. You build one with a custom filter menu template: a small component that shows the checkboxes and turns the checked values into an `OR` group of `eq` filters through the `FilterService`. This works on 4.8.0.

## 1. The multi-check filter component

```ts
// multicheck-filter.component.ts
import { AfterViewInit, Component, Input } from '@angular/core';
import { FilterService } from '@progress/kendo-angular-grid';
import { CompositeFilterDescriptor, FilterDescriptor, distinct } from '@progress/kendo-data-query';

@Component({
  selector: 'app-multicheck-filter',
  template: `
    <ul class="multicheck-list">
      <li *ngIf="showSearch">
        <input class="k-textbox" placeholder="Search..." (input)="onSearch($event.target.value)" />
      </li>
      <li *ngFor="let item of currentData"
          (click)="toggle(valueOf(item))"
          [ngClass]="{ 'k-state-selected': isSelected(item) }">
        <input type="checkbox" class="k-checkbox"
               [id]="'chk-' + field + '-' + valueOf(item)"
               [checked]="isSelected(item)" />
        <label class="k-checkbox-label" [for]="'chk-' + field + '-' + valueOf(item)">
          {{ textOf(item) }}
        </label>
      </li>
    </ul>
  `,
  styles: [`
    .multicheck-list { list-style: none; margin: 0; padding: 0; max-height: 250px; overflow-y: auto; }
    .multicheck-list li { padding: 4px 8px; cursor: pointer; }
  `]
})
export class MultiCheckFilterComponent implements AfterViewInit {
  @Input() public currentFilter: CompositeFilterDescriptor;
  @Input() public filterService: FilterService;
  @Input() public field: string;
  @Input() public data: any[] = [];          // the full grid data (or a list of options)
  @Input() public isPrimitive = false;       // true if data is e.g. ['A', 'B', 'C']
  @Input() public textField: string;
  @Input() public valueField: string;

  public currentData: any[] = [];
  public showSearch = true;
  private value: any[] = [];

  public ngAfterViewInit(): void {
    // distinct values of the column, unless a primitive list was passed in
    this.currentData = this.isPrimitive ? this.data : distinct(this.data, this.valueField);
    this.value = this.flatten(this.currentFilter).map(f => f.value);
    this.showSearch = typeof this.textOf(this.currentData[0]) === 'string';
  }

  public textOf = (item: any) => this.isPrimitive ? item : item[this.textField];
  public valueOf = (item: any) => this.isPrimitive ? item : item[this.valueField];

  public isSelected(item: any): boolean {
    return this.value.some(v => v === this.valueOf(item));
  }

  public toggle(val: any): void {
    this.value = this.value.includes(val)
      ? this.value.filter(v => v !== val)
      : [...this.value, val];

    this.filterService.filter({
      logic: 'or',
      filters: this.value.map(v => ({ field: this.field, operator: 'eq', value: v }))
    });
  }

  public onSearch(text: string): void {
    const source = this.isPrimitive ? this.data : distinct(this.data, this.valueField);
    this.currentData = source.filter(i =>
      String(this.textOf(i)).toLowerCase().includes(text.toLowerCase()));
  }

  private flatten(filter: CompositeFilterDescriptor): FilterDescriptor[] {
    return (filter?.filters || []).reduce((acc: FilterDescriptor[], f: any) =>
      acc.concat(f.filters ? this.flatten(f) : [f]), []);
  }
}
```

## 2. Use it in the grid column

```html
<kendo-grid
  [data]="gridView"
  [filter]="filter"
  filterable="menu"
  (filterChange)="filterChange($event)">

  <kendo-grid-column field="ProductName" title="Product"></kendo-grid-column>

  <kendo-grid-column field="Category" title="Category">
    <ng-template kendoGridFilterMenuTemplate
                 let-column="column"
                 let-filter="filter"
                 let-filterService="filterService">
      <app-multicheck-filter
        [field]="column.field"
        [currentFilter]="filter"
        [filterService]="filterService"
        [data]="allData"
        textField="Category"
        valueField="Category">
      </app-multicheck-filter>
    </ng-template>
  </kendo-grid-column>
</kendo-grid>
```

## 3. Component code (client-side filtering)

```ts
import { CompositeFilterDescriptor, process } from '@progress/kendo-data-query';

export class MyGridComponent {
  public allData: any[] = [/* your data */];
  public filter: CompositeFilterDescriptor = { logic: 'and', filters: [] };
  public gridView = process(this.allData, { filter: this.filter });

  public filterChange(filter: CompositeFilterDescriptor): void {
    this.filter = filter;
    this.gridView = process(this.allData, { filter });
  }
}
```

Remember to add `MultiCheckFilterComponent` to the `declarations` of the module where the grid lives.

## Things to know for this version

- **Nested filter shape:** The grid's filter ends up as `AND [ OR [Category eq A, Category eq B], ...other columns ]`. `process()` handles that fine. If you filter on the server, your backend must handle nested composite filters, or you can flatten the `OR` group into an `IN (...)` list yourself.
- **Filter and Clear buttons:** In `filterable="menu"` mode, ticking checkboxes only stages the filter. It's applied when the user clicks **Filter**, and **Clear** resets it. This is the standard menu behaviour.
- **Option source:** If the full data isn't on the client (server paging), pass a separate list of options instead of `allData`, e.g. `['A', 'B', 'C']` with `[isPrimitive]="true"`, or objects with `textField`/`valueField`.
- **Styling:** The `k-state-selected`, `k-checkbox` and `k-checkbox-label` classes match the older Kendo themes used with Grid 4.x. Newer theme versions changed the checkbox markup, so adjust them if your theme package is newer than the grid.

If you're using `filterable="row"` (the filter cell under the header) instead of the menu, the pattern is the same but uses `kendoGridFilterCellTemplate`. In that case it's usually best to put a `kendo-multiselect` in the cell rather than a list of checkboxes. I can show that version if that's your setup.




