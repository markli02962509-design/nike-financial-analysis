# NIKE, Inc. — Financial Analysis & Equity Valuation

**Microsoft Excel | Financial Statement Analysis | Comparable Company Valuation | Sensitivity Analysis**

An independent financial analysis project examining NIKE's historical financial performance from FY2022 to FY2026 and estimating its implied equity valuation through comparable company analysis.

This project was developed to strengthen my practical Excel proficiency and understanding of financial accounting, corporate finance, and equity valuation.

**[Download the Excel Workbook](https://raw.githubusercontent.com/markli02962509-design/nike-financial-analysis/main/Nike_Financial_Analysis.xlsx)**

## Dashboard Overview

![NIKE Financial Analysis Dashboard](dashboard.png)

The interactive dashboard features a fiscal year selector, financial metric explorer, historical performance charts, and a consolidated equity valuation summary.

## Project Highlights

| Category | Scope |
|---|---|
| Historical Financial Statements | 5 fiscal years (FY2022–FY2026) |
| Financial Metrics | 25+ |
| Comparable Companies | 6 |
| Valuation Methodologies | 3 |
| Sensitivity Scenarios | 49 |
| Interactive Charts and Visualizations | 4 dashboard charts |
| Workbook Structure | 9 interconnected worksheets |

## Excel Skills Demonstrated

| Category | Functions and Features |
|---|---|
| Lookup and Referencing | XLOOKUP, nested XLOOKUP, two-way lookups |
| Dynamic Arrays | FILTER, dynamic spill ranges |
| Conditional Analysis | IF, COUNTIF, COUNTIFS |
| Statistical Analysis | MEDIAN, AVERAGE, MIN, MAX, PERCENTILE.INC |
| Weighted Calculations | SUMPRODUCT |
| Data Management | Excel Tables, structured references, data validation |
| What-If Analysis | Two-variable data tables, Goal Seek |
| Data Visualization | Combination charts, clustered columns, line charts, floating bar charts |
| Model Auditing | Reconciliation checks, conditional formatting, error detection |

## Historical Financial Performance

Financial figures in USD millions, except percentages.

| Financial Metric | FY2022 | FY2023 | FY2024 | FY2025 | FY2026 |
|---|---:|---:|---:|---:|---:|
| Revenue | 46,710 | 51,217 | 51,362 | 46,309 | 46,398 |
| Operating Income | 6,675 | 5,915 | 6,311 | 3,702 | 3,797 |
| Operating Margin | 14.29% | 11.55% | 12.29% | 7.99% | 8.18% |
| Net Income | 6,046 | 5,070 | 5,700 | 3,219 | 3,108 |
| Free Cash Flow | 4,430 | 4,872 | 6,617 | 3,268 | 2,184 |
| ROIC | 59.43% | 40.34% | 44.71% | 25.80% | 23.45% |

### Key Findings

**1. Profitability deterioration**

Despite relatively stable revenue between FY2022 and FY2026, NIKE's operating margin declined from 14.29% to 8.18%, a contraction of approximately 611 basis points.

**2. Increasing cash flow pressure**

Free cash flow declined by 33.17% in FY2026 compared with FY2025. Dividends represented 110.21% of annual free cash flow, while total shareholder distributions represented 116.90%.

**3. Working capital efficiency**

Reported Days Sales Outstanding increased from 36.04 days in FY2025 to 41.88 days in FY2026. After excluding a $684 million tariff refund receivable, adjusted DSO decreased to 39.19 days, indicating that underlying collection efficiency may still have deteriorated.

## Comparable Company Valuation

The analysis benchmarks NIKE against six publicly traded companies in the athletic apparel and footwear industry.

- Adidas
- Puma
- Lululemon
- Deckers Outdoor
- On Holding
- Under Armour

The valuation uses trailing twelve-month financial data and market prices as of December 23, 2026.

![Comparable company financial data and peer valuation statistics](comparables.png)

| Valuation Method | Weight | Bear Case | Base Case | Bull Case |
|---|---:|---:|---:|---:|
| P/E | 30% | $18.25 | $26.21 | $33.47 |
| EV/EBITDA | 50% | $19.56 | $32.83 | $37.72 |
| EV/Revenue | 20% | $22.09 | $31.86 | $44.98 |
| **Weighted Implied Share Price** | **100%** | **$19.67** | **$30.65** | **$37.90** |
| **Implied Upside / Downside** | | **−40.40%** | **−7.14%** | **14.80%** |

Reference share price — $33.01

The bear, base and bull cases correspond to the 25th, 50th and 75th percentiles of eligible peer valuation multiples.

The valuation weights reflect subjective analytical assumptions. Results are sensitive to peer selection, differences in profitability, accounting policies and market conditions.

## Sensitivity & Reverse Valuation Analysis

A two-variable Excel data table evaluates 49 combinations of EBITDA growth and EV/EBITDA multiple adjustments.

| Variable | Range | Increment |
|---|---|---|
| EBITDA Growth | −15% to +15% | 5 percentage points |
| EV/EBITDA Multiple Adjustment | −3.00x to +3.00x | 1.00x |

![Implied share price sensitivity to EBITDA growth and multiple adjustments](sensitivity.png)

The analysis produces implied share prices ranging from $19.53 to $48.99 under the modeled assumptions.

A supplementary reverse valuation analysis calculates the EBITDA growth or valuation multiple required to justify a specified target share price.

## Workbook Structure

| Worksheet | Description |
|---|---|
| Dashboard | Interactive financial performance and valuation overview |
| Income Statement | Historical earnings, growth, margins and EBITDA analysis |
| Balance Sheet | Historical assets, liabilities, equity and working capital |
| Cash Flow | Operating, investing and financing activities |
| Financial Ratios | Liquidity, solvency, efficiency, profitability and earnings quality |
| Comparables | Peer financial data and dynamic valuation statistics |
| Valuation | Comparable company valuation and weighted scenario analysis |
| Sensitivity | Two-variable sensitivity and reverse valuation analysis |
| Sources | Data sources, analytical methodology and model limitations |

## How to Use
> **Excel Compatibility:** For full functionality, open the workbook in Microsoft Excel for Microsoft 365 on desktop. Excel may open downloaded files in Protected View. If you trust the file and its source, select **Enable Editing** to use the interactive dropdowns, adjustable assumptions, and sensitivity analysis features.

1. Download the Excel workbook and open it in Microsoft Excel for Microsoft 365.
2. Navigate to the Dashboard worksheet and select a fiscal year.
3. Use the Metric Explorer to examine individual financial ratios.
4. Adjust peer inclusion settings on the Comparables worksheet.
5. Modify valuation weights and observe changes in implied share prices.
6. Explore alternative assumptions on the Sensitivity worksheet.

Yellow cells indicate adjustable inputs. Reconciliation checks are included throughout the workbook to help identify calculation inconsistencies.

## Data Sources

- NIKE, Inc. FY2022, FY2024 and FY2026 Form 10-K filings
- SEC EDGAR
- Stock Analysis

Detailed source links, calculation methodologies, assumptions and limitations are documented in the Sources worksheet.

## Project Background

I completed this self-directed project to develop practical Excel skills and gain experience applying financial accounting and valuation concepts.

AI-assisted tutoring was used for learning financial concepts, troubleshooting Excel formulas and reviewing calculations. I manually constructed the workbook, implemented the formulas and tested its functionality.

## Disclaimer

This project was developed for educational and portfolio purposes. All valuations are illustrative and subject to the assumptions and limitations documented in the workbook. This analysis does not constitute investment advice.
