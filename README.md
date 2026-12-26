# Retail-sale: Power BI Sales Dashboard

End-to-end Power BI project on 1M retail sales rows (2023–2025): Power Query cleaning, a star schema with 1 fact and 4 dimension tables, DAX measures and an interactive dashboard tracking sales, profit, margin, YoY growth and regional, category and store performance.

![Dashboard]<img width="1367" height="682" alt="retail-dashpoard" src="https://github.com/user-attachments/assets/b4a0bb8e-8af4-44a2-aade-74696f1490b8" />


## Dataset

`Retail_Sales_Flat.csv` is a single flat file with **1,000,000 rows and 32 columns**, covering order dates from 1 January 2023 to 31 December 2025 (shipping runs to 7 January 2026). It holds 20,000 customers, 160 products in 5 categories and 35 stores of 4 types.

## Project workflow

1. Import and clean the CSV in Power Query.
2. Split the flat table into a fact table and dimension tables.
3. Build the star schema and relationships.
4. Write DAX measures.
5. Design the dashboard.

## 1. Data cleaning (Power Query)

- Promoted the first row to headers.
- Set data types (text, date, whole number, decimal).
- Removed descriptive columns from the fact table, keeping keys, order details and numeric values.
- Kept only the relevant columns in each dimension, removed duplicates on the ID and sorted by it.

**Quality checks on the source file:** no missing values, no fully duplicated rows, unique `OrderID`, and no ship date earlier than its order date. `SalesAmount` matches `Quantity × UnitPrice × (1 − Discount)` and `Profit` matches `SalesAmount − TotalCost`, within 1 EGP.

Replace the file path below with your own. No-op filter steps (`each true`) are omitted.

### Fact table

```m
let
    Source = Csv.Document(File.Contents("C:\path\to\Retail_Sales_Flat.csv"), [Delimiter=",", Columns=32, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers", {
        {"OrderID", type text}, {"OrderDate", type date}, {"ShipDate", type date}, {"ShipMode", type text}, {"PaymentMethod", type text}, {"CustomerID", type text}, {"CustomerName", type text}, {"Gender", type text}, {"AgeGroup", type text}, {"Segment", type text}, {"CustomerCity", type text}, {"CustomerGovernorate", type text}, {"CustomerRegion", type text},
        {"ProductID", type text}, {"ProductName", type text}, {"Brand", type text}, {"Subcategory", type text}, {"Category", type text}, {"UnitCost", type number}, {"ListPrice", Int64.Type}, {"StoreID", type text}, {"StoreName", type text}, {"StoreType", type text}, {"StoreCity", type text}, {"StoreGovernorate", type text}, {"StoreRegion", type text},
        {"Quantity", Int64.Type}, {"UnitPrice", Int64.Type}, {"Discount", type number}, {"SalesAmount", type number}, {"TotalCost", type number}, {"Profit", type number}}),
    #"Removed Columns" = Table.RemoveColumns(#"Changed Type", {"CustomerName", "Gender", "AgeGroup", "Segment", "CustomerCity", "CustomerGovernorate", "CustomerRegion", "ProductName", "Brand", "Subcategory", "Category", "UnitCost", "ListPrice", "StoreName", "StoreType", "StoreCity", "StoreGovernorate", "StoreRegion"})
in
    #"Removed Columns"
```

### customer dim

```m
let
    Source = Csv.Document(File.Contents("C:\path\to\Retail_Sales_Flat.csv"), [Delimiter=",", Columns=32, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers", {
        {"OrderID", type text}, {"OrderDate", type date}, {"ShipDate", type date}, {"ShipMode", type text}, {"PaymentMethod", type text}, {"CustomerID", type text}, {"CustomerName", type text}, {"Gender", type text}, {"AgeGroup", type text}, {"Segment", type text}, {"CustomerCity", type text}, {"CustomerGovernorate", type text}, {"CustomerRegion", type text},
        {"ProductID", type text}, {"ProductName", type text}, {"Brand", type text}, {"Subcategory", type text}, {"Category", type text}, {"UnitCost", type number}, {"ListPrice", Int64.Type}, {"StoreID", type text}, {"StoreName", type text}, {"StoreType", type text}, {"StoreCity", type text}, {"StoreGovernorate", type text}, {"StoreRegion", type text},
        {"Quantity", Int64.Type}, {"UnitPrice", Int64.Type}, {"Discount", type number}, {"SalesAmount", type number}, {"TotalCost", type number}, {"Profit", type number}}),
    #"Removed Other Columns" = Table.SelectColumns(#"Changed Type", {"CustomerID", "CustomerName", "Gender", "AgeGroup", "Segment", "CustomerCity", "CustomerGovernorate", "CustomerRegion"}),
    #"Removed Duplicates" = Table.Distinct(#"Removed Other Columns", {"CustomerID"}),
    #"Sorted Rows" = Table.Sort(#"Removed Duplicates", {{"CustomerID", Order.Ascending}})
in
    #"Sorted Rows"
```

### product dim

```m
let
    Source = Csv.Document(File.Contents("C:\path\to\Retail_Sales_Flat.csv"), [Delimiter=",", Columns=32, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers", {
        {"OrderID", type text}, {"OrderDate", type date}, {"ShipDate", type date}, {"ShipMode", type text}, {"PaymentMethod", type text}, {"CustomerID", type text}, {"CustomerName", type text}, {"Gender", type text}, {"AgeGroup", type text}, {"Segment", type text}, {"CustomerCity", type text}, {"CustomerGovernorate", type text}, {"CustomerRegion", type text},
        {"ProductID", type text}, {"ProductName", type text}, {"Brand", type text}, {"Subcategory", type text}, {"Category", type text}, {"UnitCost", type number}, {"ListPrice", Int64.Type}, {"StoreID", type text}, {"StoreName", type text}, {"StoreType", type text}, {"StoreCity", type text}, {"StoreGovernorate", type text}, {"StoreRegion", type text},
        {"Quantity", Int64.Type}, {"UnitPrice", Int64.Type}, {"Discount", type number}, {"SalesAmount", type number}, {"TotalCost", type number}, {"Profit", type number}}),
    #"Removed Other Columns" = Table.SelectColumns(#"Changed Type", {"ProductID", "ProductName", "Brand", "Subcategory", "Category", "UnitCost", "ListPrice"}),
    #"Removed Duplicates" = Table.Distinct(#"Removed Other Columns", {"ProductID"}),
    #"Sorted Rows" = Table.Sort(#"Removed Duplicates", {{"ProductID", Order.Ascending}})
in
    #"Sorted Rows"
```

### store dim

```m
let
    Source = Csv.Document(File.Contents("C:\path\to\Retail_Sales_Flat.csv"), [Delimiter=",", Columns=32, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers", {
        {"OrderID", type text}, {"OrderDate", type date}, {"ShipDate", type date}, {"ShipMode", type text}, {"PaymentMethod", type text}, {"CustomerID", type text}, {"CustomerName", type text}, {"Gender", type text}, {"AgeGroup", type text}, {"Segment", type text}, {"CustomerCity", type text}, {"CustomerGovernorate", type text}, {"CustomerRegion", type text},
        {"ProductID", type text}, {"ProductName", type text}, {"Brand", type text}, {"Subcategory", type text}, {"Category", type text}, {"UnitCost", type number}, {"ListPrice", Int64.Type}, {"StoreID", type text}, {"StoreName", type text}, {"StoreType", type text}, {"StoreCity", type text}, {"StoreGovernorate", type text}, {"StoreRegion", type text},
        {"Quantity", Int64.Type}, {"UnitPrice", Int64.Type}, {"Discount", type number}, {"SalesAmount", type number}, {"TotalCost", type number}, {"Profit", type number}}),
    #"Removed Other Columns" = Table.SelectColumns(#"Changed Type", {"StoreID", "StoreName", "StoreType", "StoreCity", "StoreGovernorate", "StoreRegion"}),
    #"Removed Duplicates" = Table.Distinct(#"Removed Other Columns", {"StoreID"}),
    #"Sorted Rows" = Table.Sort(#"Removed Duplicates", {{"StoreID", Order.Ascending}})
in
    #"Sorted Rows"
```

## 2. Data modelling

A star schema with one fact table, four dimensions (`customer dim`, `product dim`, `store dim`, `date dim`) and a separate `measure` table.

| From (many) | To (one) | Status |
|---|---|---|
| Fact table[CustomerID] | customer dim[CustomerID] | Active |
| Fact table[ProductID] | product dim[ProductID] | Active |
| Fact table[StoreID] | store dim[StoreID] | Active |
| Fact table[OrderDate] | date dim[Date] | Active |
| Fact table[ShipDate] | date dim[Date] | Inactive |

All filters flow in one direction, from dimension to fact. The inactive ship date relationship can be activated in a measure with `USERELATIONSHIP`.

![Star schema]<img width="793" height="485" alt="retail-star schema" src="https://github.com/user-attachments/assets/108d9996-7ac9-4f49-a315-9aec4876ff11" />

![Relationships]<img width="1042" height="651" alt="relation retail" src="https://github.com/user-attachments/assets/ae7103a0-5beb-4a43-9c57-269ac7759225" />


## 3. DAX measures

```dax
totalsale = SUM('Fact table'[SalesAmount])
total profit = SUM('Fact table'[Profit])
PROFIT% = DIVIDE([total profit], [totalsale])
order = DISTINCTCOUNT('Fact table'[OrderID])
average order value = DIVIDE([totalsale], [order])
TOTALcustomer = DISTINCTCOUNT('customer dim'[CustomerID])
sales last year = CALCULATE([totalsale], SAMEPERIODLASTYEAR('date dim'[Date]))
YOY % = DIVIDE([totalsale] - [sales last year], [sales last year])
yoy color = IF([YOY %] >= 0, "#2E7D32", "#E53935")
```

`TOTALcustomer` counts every customer in the customer table, so date filters do not change it. To count customers who actually bought in the selected period, use `DISTINCTCOUNT('Fact table'[CustomerID])`.

## 4. Dashboard

| Visual | Content |
|---|---|
| KPI cards | Sales, profit, profit %, orders, average order value, customers |
| Line chart | Monthly sales against last year |
| Bar chart | Sales by category |
| Matrix | Region → governorate → city with sales, profit, profit % and YoY % |
| Donut chart | Sales by store type |
| Slicers | Year, category, customer region |
| Button | Reset filters |

## Key insights (2025)

- Sales reached **EGP 4.54bn** (+16% on 2024), with **EGP 1.08bn** profit (23.8% margin).
- **385,126 orders**, averaging about EGP 11,800 each.
- Electronics is the largest category at about 51% of sales.
- Greater Cairo leads the regions with EGP 1.55bn.
- Online is the largest store type (30.75%), followed by Hypermarket (28.47%).
- November and December are the peak months.

## Tools

Power BI Desktop, Power Query (M), DAX
