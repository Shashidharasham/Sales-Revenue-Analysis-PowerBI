# Sales & Revenue Analysis Dashboard
## Open the editable Power BI project
1. Extract the ENTIRE ZIP into a local folder (not directly from inside the ZIP).
2. Open SalesRevenue.pbip in a recent Windows version of Power BI Desktop.
3. If prompted, enable the Power BI Project / enhanced report format preview features in File > Options and settings > Options > Preview features, then restart Desktop and reopen.
4. Select Home > Refresh to load the self-contained imported data into the model. No database credentials, drive paths or extra downloads are required.
5. Choose File > Save As and select Power BI Desktop (.pbix) if you need the single-file submission format. Keep the extracted project folders together if you continue editing the PBIP.
6. Optionally, choose View > Themes > Browse for themes and select SalesRevenue_Theme.json to apply the full palette.

## Dataset
Sales_Transactions.csv contains 50,000 synthetic retail transaction lines, 18 original columns and dates from Jan 2024 to Dec 2025. All persons are placeholder IDs; this is simulated practice data, not actual company sales. Multiple lines can share one order. The Power Query partition embeds a compressed copy of the CSV in batches and uses Csv.Document to import, type, trim, validate and deduplicate data; Year, Month, Month_Sort and Quarter are derived in Power Query. The standalone CSV is included for inspection or separate Excel/CSV import.

## Dashboard pages
- Executive Overview: gross sales, net revenue, profit, orders, volume, margin, trends, category and channel comparisons.
- Product Performance: sales and profitability KPIs, top products, category/subcategory performance and detail table.
- Revenue & Profit: revenue, cost, profit, margin, monthly performance, discount and margin analysis.
- Customers & Regions: unique customers, orders, average order value, geographic comparison, payment methods and customer segment.
All pages have four interactive dropdown slicers. Standard report page tabs provide navigation.

## Definitions
Gross sales = quantity times unit price. Total revenue = gross sales less line-level discounts. Gross profit = revenue minus product cost (does not deduct overheads or taxes). Distinct order IDs and distinct customer IDs are used for counts. Average order value = net revenue divided by distinct order count. Average discount is weighted by gross sales. Top-ten visuals use DAX rank measures in the current filter selection.

## Expected full-data check
- Transaction Lines: 50000
- Orders: 32863
- Customers: 7408
- Units Sold: 117343
- Gross Sales: 269152302.85
- Net Revenue: 246088762.06
- Cost: 181334467.43
- Gross Profit: 64754294.63
- Margin Pct: 26.31
- Top Product: Laptop
- Top Category: Electronics
- Top Month: 2025-10
- Top State: Tamil Nadu

## Verification
The project definition and dataset have been generated and structurally checked outside Power BI Desktop. The Desktop rendering and PBIX export have not been executed in this environment. If Desktop prompts for a refresh, allow it.
