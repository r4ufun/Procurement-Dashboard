# Procurement Performance Dashboard

An Excel dashboard that tracks purchase requisitions (PRs) from request to purchase order (PO), measures negotiation savings, and scores vendor delivery performance.

**Built by:** Raufun Rouf Rommo, Industrial and Production Engineering graduate (AUST)

> **Data note:** All data is simulated sample data created for demonstration. It contains no real company, vendor or price information.

## What it shows

| KPI | Definition |
|---|---|
| PR clearance rate | POs issued / PRs raised |
| Total PO value and savings (BDT) | Sum of PO value; sum of (initial quote - negotiated price) x quantity |
| Average savings % | Savings on negotiated PRs only |
| Average PR-to-PO days | PO date - PR date |
| On-time delivery % | Deliveries on or before the promised date |

## Workbook contents

- **Dashboard:** KPI cards, spend and savings by category, monthly PR clearance, and four charts.
- **Data:** 150 sample PRs (January to June 2026). Blue cells are inputs; black cells are formulas.
- **Vendor Scorecard:** orders, on-time %, average delay, average savings and an A/B/C rating per vendor.
- **About:** purpose, data note, how to use, definitions.

## How to use

1. Open `Procurement_Performance_Dashboard.xlsx` in Excel.
2. Edit or add rows in the **Data** sheet; the Dashboard and Vendor Scorecard update automatically.
3. If you add rows beyond row 151, extend the formula ranges (`Data!$A$2:$S$151`).

## Skills demonstrated

Excel formulas (SUMIFS, COUNTIFS, AVERAGEIFS, IFERROR), KPI design, charts, vendor performance analysis and data structuring.
