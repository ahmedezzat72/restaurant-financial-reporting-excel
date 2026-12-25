# Restaurant Financial Reporting in Excel

Sample-data Excel models for the financial reporting work restaurant owners need every month: branch profit and loss, daily sales versus collections, weekly prime cost, and dish costing.

> **SAMPLE data only.** Every name and figure is fictional. No employer or client data is included. Each workbook is a standalone sample with its own independent figures, so totals are not meant to tie from one workbook to another.

## Workbooks

### 1. Restaurant Monthly P&L & Expense Analysis

[`workbooks/Restaurant-Monthly-PL-Expense-Analysis-SAMPLE.xlsx`](workbooks/Restaurant-Monthly-PL-Expense-Analysis-SAMPLE.xlsx)

Revenue by channel (dine-in, delivery, takeaway, catering), food cost from stock movement (opening stock + purchases − closing stock), labor cost, direct and fixed expenses, net margin, and expense-category analysis. The year-to-date view covers revenue, net profit and net margin from prior-month summary inputs.

Sample month: revenue EGP 1,355,750 · food cost 30.6% · labor 26.6% · net profit EGP 164,970 (12.2%).

![Restaurant monthly P&L dashboard](screenshots/restaurant-monthly-pl.png)

### 2. Daily Sales & Collections Reconciliation

[`workbooks/Daily-Sales-Collections-Reconciliation-SAMPLE.xlsx`](workbooks/Daily-Sales-Collections-Reconciliation-SAMPLE.xlsx)

Daily sales compared with cash collected and gross card and payment-gateway settlements (before commission). Commission charged is entered separately and checked against the expected commission at the rates in `Settings`. Cash over/short, collection differences and commission differences are flagged `REVIEW` when they exceed the tolerance, so differences stay visible until they are explained and closed.

Sample month: sales EGP 1,290,690 · collected 100.0% of sales · 3 days flagged REVIEW, 28 days OK.

![Daily sales and collections reconciliation](screenshots/daily-sales-collections-reconciliation.png)

### 3. Weekly Prime Cost Dashboard

[`workbooks/Weekly-Prime-Cost-Dashboard-SAMPLE.xlsx`](workbooks/Weekly-Prime-Cost-Dashboard-SAMPLE.xlsx)

Food cost and labor cost as a percentage of sales by week, compared with target. The monthly view is sales-weighted, so a weak week is visible before month-end. The prime-cost target is a formula (food target + labor target), and each REVIEW week records its main driver.

Sample month: prime cost 56.5% against a 55.0% target · 4 of 5 weeks flagged REVIEW.

![Weekly prime cost dashboard](screenshots/weekly-prime-cost-dashboard.png)

### 4. Dish Cost & Food Cost Calculator

[`workbooks/Dish-Cost-Food-Cost-Calculator-SAMPLE.xlsx`](workbooks/Dish-Cost-Food-Cost-Calculator-SAMPLE.xlsx)

Ingredient quantities, purchase costs and waste allowance build dish cost, food-cost percentage, margin and a suggested selling price for the target food cost. A recipe line with no waste entry uses the default waste percentage from `Settings`.

Sample menu: 8 dishes costed from 34 recipe lines · average food cost 28.0% against a 30% target · 2 dishes flagged REVIEW.

![Dish cost calculator](screenshots/dish-cost-calculator.png)

## How to use

1. Download a workbook and open it in Microsoft Excel. Formulas calculate on open.
2. Start with the `Guide_Notes` sheet in each file — it explains the purpose, inputs, formulas and follow-up for that workbook.
3. Type only in the yellow cells. Blue cells are formulas; do not type over them.

## Workbook conventions

- Yellow cells are inputs. Blue cells are formulas.
- Report figures are formula-driven, and check cells prove summaries tie back to inputs.
- For a new month, copy the file, clear the yellow input cells, and update the dates, month titles and `Settings` values for the new month.

## Sample data

[`sample-data/daily-sales-collections-sample.csv`](sample-data/daily-sales-collections-sample.csv) is a three-row illustrative extract of the daily sales-versus-collections layout (difference = total collections − sales). It is not an import file for the workbooks, and its figures are independent of the workbook sample month.

## About the author

Ahmed Ezzat Ahmed is an accountant in Cairo, Egypt, working remotely with restaurant and small-business reporting. He currently prepares financial reports and reconciles revenue across three restaurant branches.

- Portfolio: https://ahmedezzat72.github.io/
- LinkedIn: https://www.linkedin.com/in/ahmedezzat72/

These files are published as portfolio samples. Please contact the author before reusing or redistributing them commercially.
