# Online Retail Sales Analysis | Excel & Power BI

A data analysis and business intelligence project using the **Online Retail** transaction dataset. The project explores sales performance over time, across countries, and among customers, with a Power BI report for visual exploration.

## Project objective

Analyze online retail transactions to understand revenue trends, country-level performance, and high-value customers. Present the results in a dashboard that supports business-oriented questions.

## Dataset at a glance

| Attribute | Value |
|---|---:|
| Records | 541,909 |
| Columns | 8 |
| Date range | 1 Dec 2010 – 9 Dec 2011 |
| Countries | 38 |
| Distinct invoices | 25,900 |
| Distinct non-null customers | 4,372 |
| Duplicate rows detected | 5,268 |

The workbook supplied with this project contains one sheet, `Online Retail`, with the transaction-level data.

### Dataset columns

| Column | Description |
|---|---|
| `InvoiceNo` | Invoice identifier |
| `StockCode` | Product / stock identifier |
| `Description` | Product description |
| `Quantity` | Quantity on the invoice line |
| `InvoiceDate` | Date and time of the transaction |
| `UnitPrice` | Unit price |
| `CustomerID` | Customer identifier |
| `Country` | Customer's country |

## Tools

- **Microsoft Excel** – source workbook and data inspection.
- **Microsoft Power BI Desktop** – dashboard and visual analysis.

## Dashboard contents

The supplied PBIX report contains one report page with these visuals:

1. Monthly revenue line chart.
2. Top 10 country column chart.
3. Top 10 customer column chart.
4. Country filled map.

**Important dashboard validation note:** the current PBIX visual queries apply country filters (including Netherlands and excluding United Kingdom in relevant visuals). The country and customer charts also use **Max of Sales**, rather than **Sum of Sales**, as their displayed Sales aggregation. Therefore, those visuals should not be described as total-revenue rankings in their current state. See [Dashboard review](docs/dashboard-review.md) for the exact observations and recommended fixes.

## Verified dataset observations

These figures are calculated directly from the supplied workbook using `Sales = Quantity × UnitPrice` at transaction-line level. They are dataset-level checks, not necessarily the values shown by every currently filtered Power BI visual.

- Total line-value sum across all records: **9,747,747.93**.
- 2011 line-value sum across all records: **8,998,790.91**.
- Highest 2011 monthly line-value sum: **November, 1,461,756.25**.
- Highest country by all-record line-value sum: **United Kingdom, 8,187,806.36**.
- Next highest countries by all-record line-value sum: Netherlands (**284,661.54**), EIRE (**263,276.82**), Germany (**221,698.21**), and France (**197,403.90**).

## Data quality checks

The supplied workbook contains:
- 1,454 missing `Description` values.
- 135,080 missing `CustomerID` values.
- 5,268 duplicate rows.
- 10,624 rows with negative `Quantity`.
- 2 rows with negative `UnitPrice`.
- 2,515 rows with zero `UnitPrice`.

## Repository structure

```text
online-retail-sales-analysis/
├── data/
│   └── README.md
├── dashboard/
│   └── README.md
├── docs/
│   ├── dashboard-review.md
│   └── methodology-and-data-quality.md
├── screenshots/
│   └── README.md
├── Online Retail Data Set.xlsx
├── Online Retail new.pbix
└── README.md
```

## How to use

1. Download or clone the repository.
2. Open `Online Retail Data Set.xlsx` in Excel.
3. Open `Online Retail new.pbix` in Power BI Desktop.
4. Review the dashboard filters and aggregation settings before interpreting the rankings.
5. Compare dashboard results with the workbook after applying the same filters and calculation logic.

## Author

**[Ashlesha Shinde]**  
Aspiring Data Analyst | Excel | Power BI | Data Analysis

[LinkedIn](https://www.linkedin.com/in/ashlesha-shinde-19064532a/)
