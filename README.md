# flipkart-regional-sales-analysis

## About the project

This project looks at the sales of a company from **2014 to 2018**.
It finds the key revenue and profit drivers across products, channels and regions.
It also shows seasonal trends and outliers.
The goal is to help with pricing, promotions and market expansion.

The data analysis is in a Python notebook.
The results are shown in a Power BI dashboard.

## Files

| File | What it is |
| --- | --- |
| `Sales Dashboard.pbix` | The Power BI dashboard. Open it in Power BI Desktop. |
| `Regional_Sales_Dashboard.pbix` | A saved copy of the same dashboard. |
| `dashboard.png` | A picture of the dashboard. |
| `final.csv` | The clean data that the dashboard uses. |
| `FlipKarttt_Regional_Sales_Analysis (1).ipynb` | The Python notebook with the analysis. |
| `Regional Sales Dataset.xlsx` | The first data file. The notebook reads it. |
| `file.csv` | An old data file. The dashboard does not use it. |
| `final.csv.xlsx` | An Excel copy of `final.csv`. |
| `tools/build_pbix.py` | A script that builds the dashboard file. |
| `build/base.pbix` | The base file that the script changes. |

## The data

`final.csv` has **64,104 rows**.
The dates go from 2014-01-01 to 2018-02-28.

Main columns:

| Column | Meaning |
| --- | --- |
| `order_number`, `order_date` | The order and its date |
| `customer_name` | The customer |
| `channel` | How the customer bought: Wholesale, Distributor or Export |
| `product_name`, `order_quantity`, `unit_price` | The product and the units sold |
| `revenue`, `cost`, `total_cost`, `profit`, `profit_margin_pct` | Money values |
| `region`, `state_name`, `lat`, `lon` | Where the sale went |
| `order_month` | The month as text, for example `2014-01` |
| `month` | The month name, for example January |

Note: the CSV has no name for the first column.
Power BI loads it as `Column1`.

## The dashboard

The dashboard has one page and 13 visuals:

1. A title: **Regional Sales Dashboard (2014 - 2018)**.
2. Three slicers on the top right: **Channel**, **Region** and **State**.
3. Four cards: **Total Revenue**, **Total Profit**, **Total Cost** and **Units Sold**.
4. **Revenue by Month**: a column chart of monthly revenue.
5. **Revenue and Profit by Region**: a clustered column chart.
6. **Revenue by Channel**: a donut chart.
7. **Revenue by Product**: a bar chart, largest revenue first.
8. **Revenue by State (Map)**: a bubble map. The bubble size is revenue.

The dashboard uses the table `final`. It has no DAX measures.
All values are sums of columns.
The Region slicer holds 4 values. If the list is too short, scroll in the slicer.

## How to open and use the dashboard

1. Open `Sales Dashboard.pbix` in Power BI Desktop.
2. Click a value in a slicer. All visuals change to show that value.
3. Press Ctrl and click more values to pick more than one.
4. Click **Home > Refresh** to load new data.

The dashboard reads `final.csv` from its full path.
If you move `final.csv`, change the data source path in **Home > Transform data > Data source settings**.
If a card number is hard to read, make the card taller or make the font smaller in the **Format** pane.

## How to build the dashboard again

You need Python 3.

```bash
python tools/build_pbix.py "Sales Dashboard.pbix"
```

The script reads `build/base.pbix` and writes a new dashboard file with the same layout.
The script needs the `final.csv` path from `build/base.pbix`.
Close Power BI Desktop before you write the file.

