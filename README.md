# The Coca-Cola Company — DCF Valuation

## Executive Summary

![Executive Summary](executive_summary.png)

### Key Valuation Results

| Metric | Base Case |
|---|---:|
| Enterprise Value | $332.06bn |
| Equity Value | $325.06bn |
| Intrinsic Share Price | $75.56 |
| Reference Share Price | $69.91 |
| Implied Upside | 8.08% |
| WACC | 5.37% |
| Terminal Growth Rate | 2.00% |

### Excel Financial Model

[Download the complete Excel model](Coca-Cola_DCF_Valuation.xlsx)

## Project Overview
This independent financial modeling project aims to estimate the intrinsic value of The Coca-Cola Company (NYSE: KO) using a Discounted Cash Flow (DCF) methodology.

## Project Objectives
- Analyze historical financial performance (2023–2025).
- Build five-year financial projections (2026–2030).
- Estimate the Weighted Average Cost of Capital (WACC).
- Perform a DCF valuation and sensitivity analysis.
- Assess corporate indebtedness and creditworthiness.

## Tools
- Microsoft Excel
- GitHub
- SEC filings and annual reports

## Data Sources
- Coca-Cola 2024 Form 10-K
- Coca-Cola 2025 Form 10-K

## Project Status
Work in progress: Historical financial analysis.

## 1. Historical Income Statement (FY2023–FY2025)

### Model Preview

![Historical Income Statement](income_statement.png.png)

### Methodology

Historical financial data was extracted from The Coca-Cola Company's 2025 Form 10-K, page 63.

The income statement was reconstructed in Microsoft Excel using financial modeling conventions:

- Blue font: hardcoded financial data.
- Black font: calculated financial metrics.
- Source references for historical data.

### Key Financial Findings

- Revenue increased from $45.75bn in 2023 to $47.94bn in 2025.
- EBIT margin recovered from 21.23% in 2024 to 28.71% in 2025.
- Net income attributable to shareowners reached $13.11bn in 2025.
- Interest coverage improved from 6.03x in 2024 to 8.32x in 2025.

### Credit Perspective

The improvement in interest coverage indicates stronger operating earnings relative to interest expenses. Further analysis of leverage, liquidity and debt maturities is required to assess the company's credit profile.

## 2. Historical Balance Sheet Analysis

### Model Preview

![Historical Balance Sheet](balance_sheet.png)

### Methodology

The historical balance sheet was reconstructed
using Coca-Cola's 2024 and 2025 Form 10-K filings.

Assets and liabilities held for sale were
reclassified for FY2023 using Note 2 of the
2024 Form 10-K to ensure consistency across
the three historical periods.

Balance sheet integrity checks were implemented
to ensure that total assets equal total
liabilities and equity.

### Key Financial Findings

- Total assets increased from $97.70bn in 2023
  to $104.82bn in 2025.
- Total equity reached $34.28bn in 2025.
- All historical balance sheet checks equal zero.

## 3. Debt and Liquidity Analysis

### Model Preview

![Debt and Liquidity Analysis](debt_liquidity_analysis.png)

### Debt Structure

Gross debt increased from $42.06bn in 2023
to $45.49bn in 2025, representing growth
of approximately 8.15%.

Net debt, defined here as gross debt less
cash and cash equivalents, increased
from $32.70bn to $35.22bn.

Approximately 92.6% of financial debt was
classified as long-term at year-end 2025.

### Leverage Analysis

Despite increasing gross debt, the
debt-to-equity ratio declined from 1.69x
in 2024 to 1.33x in 2025, reflecting
stronger equity growth.

### Liquidity Analysis

- Current Ratio: 1.46x
- Quick Ratio: 0.89x
- Cash Ratio: 0.74x

Liquidity ratios improved in 2025.
However, the current ratio was partly
supported by assets held for sale.

### DCM and Credit Perspective

The preliminary analysis indicates improved
interest coverage and liquidity ratios,
despite an increase in financial debt.

Further assessment of free cash flow,
debt maturities and refinancing requirements
is necessary to evaluate creditworthiness.

### Next Step

Historical Cash Flow Statement analysis.

## 4. Historical Cash Flow Statement

### Model Preview

![Historical Cash Flow Statement](cash_flow_statement.png)

### Methodology

The historical cash flow statement was reconstructed
using The Coca-Cola Company's FY2025 Form 10-K.

Operating, investing and financing activities were
analyzed across FY2023–FY2025.

Cash reconciliation checks were implemented to ensure
consistency between the cash flow statement and the
balance sheet.

### Key Financial Findings

- Operating cash flow declined from $11.60bn in 2023
  to $7.41bn in 2025.
- Capital expenditures increased from $1.85bn to
  $2.11bn over the same period.
- Debt issuances and repayments were nearly balanced
  in 2025, at $4.98bn and $4.97bn respectively.

## 5. Historical Free Cash Flow Analysis

### Model Preview

![Free Cash Flow Analysis](free_cash_flow_analysis.png)

Free cash flow was calculated as operating cash flow
less capital expenditures.

| Financial Metric | 2023A | 2024A | 2025A |
|---|---:|---:|---:|
| Free Cash Flow ($M) | 9,747 | 4,741 | 5,296 |
| FCF Margin | 21.30% | 10.07% | 11.05% |
| Net Debt / FCF | 3.35x | 7.11x | 6.65x |
| Dividend Coverage | 1.23x | 0.57x | 0.60x |

Reported free cash flow declined significantly
despite improving accounting profitability.

## 6. Adjusted Free Cash Flow Analysis

### Model Preview

![Adjusted Free Cash Flow](adjusted_fcf_analysis.png)

### Normalization Methodology

Two exceptional cash payments were identified
in the company's financial disclosures:

- FY2024: $6.041bn IRS tax litigation deposit.
- FY2025: $6.069bn fairlife contingent consideration
  payment.

These specific payments were added back to reported
free cash flow to assess underlying cash generation.

| Financial Metric | 2023A | 2024A | 2025A |
|---|---:|---:|---:|
| Adjusted FCF ($M) | 9,747 | 10,782 | 11,365 |
| Adjusted FCF Margin | 21.30% | 22.91% | 23.71% |
| Net Debt / Adjusted FCF | 3.35x | 3.13x | 3.10x |
| Adjusted Dividend Coverage | 1.23x | 1.29x | 1.29x |

### DCM and Credit Perspective

While reported free cash flow declined by approximately
45.7% between 2023 and 2025, adjusted free cash flow
increased by approximately 16.6%.

Net Debt / Adjusted FCF improved from 3.35x to 3.10x,
suggesting stronger underlying cash generation
relative to financial indebtedness.

However, exceptional payments remain actual cash
outflows and must be considered when assessing
liquidity and financing requirements.

### Data Sources

- Coca-Cola FY2025 Form 10-K.
- FY2024 Earnings Release, page 30.
- FY2025 Earnings Release, page 29.

---

## Next Phase: Financial Forecasting

- Revenue growth assumptions
- Operating margin projections
- Tax rate assumptions
- Capital expenditure forecasts
- Net working capital projections
- Unlevered free cash flow modeling

Forecast period: FY2026–FY2030.

## 7. Financial Assumptions and Scenario Analysis

### Historical Financial Drivers

![Historical Drivers](historical_drivers.png)

Historical financial drivers were linked directly
to the historical financial statements to ensure
consistency and automatic updates.

### Forecast Methodology

The financial forecast covers FY2026–FY2030.

Assumptions were developed using:

- Historical financial performance.
- Management guidance published in February 2026.
- Independent analyst estimates.

### Revenue Growth Assumptions

The 2026 base-case revenue growth estimate
was calculated using the following assumptions:

| Revenue Growth Component | 2026E |
|---|---:|
| Organic Revenue Growth | 4.50% |
| Currency Impact | 1.00% |
| Acquisitions & Divestitures | -4.00% |
| Estimated Revenue Growth | 1.50% |

### Dynamic Scenario Analysis

Three scenarios were developed to assess
different operating performance outcomes.

| Financial Driver | Bear Case | Base Case | Bull Case |
|---|---:|---:|---:|
| 2026 Revenue Growth | 1.00% | 1.50% | 2.00% |
| 2030 Revenue Growth | 2.50% | 3.50% | 5.00% |
| 2026 EBIT Margin | 26.50% | 28.50% | 30.00% |
| 2030 EBIT Margin | 27.50% | 30.00% | 32.00% |

### Base Case

![Base Case](assumptions_base_case.png)

### Bear Case

![Bear Case](assumptions_bear_case.png)

### Bull Case

![Bull Case](assumptions_bull_case.png)

### Operating Assumptions

- Tax rate: 20.9% in 2026 and 21% thereafter.
- D&A: 2.2% of revenue.
- 2026 CapEx: $2.2 billion.
- CapEx from 2027: 4.4% of revenue.
- Operating NWC: approximately -10.26% of revenue,
  based on FY2025 historical intensity.

### Excel Modeling Techniques

The model incorporates:

- Cross-sheet references.
- Absolute and relative cell references.
- Data Validation dropdown menus.
- XLOOKUP formulas.
- Dynamic scenario selection.
- Financial modeling color conventions.

A single scenario selector automatically updates
revenue growth, EBIT margin and the 2026
CapEx-to-revenue ratio.

### Model Limitations

Forecast assumptions are simplified analyst
estimates and should not be interpreted as
official company forecasts.

Tax, D&A, CapEx and working capital assumptions
are held consistent across scenarios, with
2026 CapEx intensity adjusting to forecast revenue.

This retrospective valuation exercise uses
FY2025 financial information and management
guidance available in February 2026.

### Next Step

Financial forecasting and unlevered free
cash flow modeling.

## 8. Financial Forecast and FCFF Modeling

### Forecast Period: FY2026–FY2030

The operating forecast is dynamically linked
to the financial assumptions and scenario selector.

### Base Case

![Base Case Forecast](financial_forecast_base_case.png)

### Bear Case

![Bear Case Forecast](financial_forecast_bear_case.png)

### Bull Case

![Bull Case Forecast](financial_forecast_bull_case.png)

### Valuation Methodology

Unlevered Free Cash Flow (FCFF) is calculated as:

FCFF = NOPAT + D&A - CapEx - Change in NWC

### Base Case Financial Projections

| USD millions | 2026E | 2030E |
|---|---:|---:|
| Revenue | 48,660 | 55,835 |
| EBIT | 13,868 | 16,750 |
| NOPAT | 10,970 | 13,233 |
| FCFF | 9,914 | 12,198 |

### Key Findings

- Projected FCFF reaches $12.20bn in 2030.
- FCFF margin increases from 20.37% to 21.85%.
- Scenario selection dynamically updates the
  operating forecast and projected cash flows.

### Model Limitations

This simplified operating forecast uses
revenue-based projections for depreciation,
capital expenditures and operating working capital.

### Next Step

Weighted Average Cost of Capital (WACC)
and discounted cash flow valuation.

## 9. Weighted Average Cost of Capital

![WACC Calculation](wacc_calculation.png)

| Financial Metric | Value |
|---|---:|
| Risk-Free Rate | 4.18% |
| Equity Risk Premium | 4.23% |
| Levered Beta | 0.33 |
| Cost of Equity | 5.58% |
| Pre-Tax Cost of Debt | 4.83% |
| After-Tax Cost of Debt | 3.82% |
| Equity Weight | 88.02% |
| Debt Weight | 11.98% |
| WACC | 5.37% |

The WACC was estimated using the CAPM,
a rating-based credit spread and market-based
capital structure weights.

The estimated discount rate is sensitive to
the selected beta and other market assumptions.

### Next Step

Discounted Cash Flow Valuation.

## 10. Discounted Cash Flow Valuation

### Base Case

![Base Case DCF](dcf_base_case.png)

### Bear Case

![Bear Case DCF](dcf_bear_case.png)

### Bull Case

![Bull Case DCF](dcf_bull_case.png)

### Valuation Summary

| Metric | Base Case |
|---|---:|
| WACC | 5.37% |
| Terminal Growth Rate | 2.00% |
| Enterprise Value | $332.06bn |
| Equity Value | $325.06bn |
| Intrinsic Share Price | $75.56 |
| Reference Market Price | $69.91 |
| Implied Upside | 8.08% |

### Scenario Analysis

| Scenario | Intrinsic Share Price |
|---|---:|
| Bear Case | $64.16 |
| Base Case | $75.56 |
| Bull Case | $87.05 |

### Valuation Limitations

Terminal value represents approximately 85.74%
of enterprise value, making the model highly
sensitive to the discount rate and perpetual
growth assumptions.

Non-operating assets and minority interests
are partly estimated using book values.

This retrospective valuation is an independent
educational exercise, not an investment recommendation.

### Next Step

WACC and terminal growth sensitivity analysis.

## 11. Sensitivity Analysis

![DCF Sensitivity Analysis](sensitivity_analysis.png)

A two-variable sensitivity matrix was developed
to assess the impact of WACC and perpetual growth
assumptions on intrinsic share value.

The base-case valuation is $75.56 per share,
using a WACC of approximately 5.37% and a
terminal growth rate of 2.00%.

The analysis highlights the model's sensitivity
to long-term valuation assumptions.

## Corporate Credit & Debt Analysis

Beyond equity valuation, this project incorporates a corporate
credit analysis to assess Coca-Cola's financial leverage,
debt servicing capacity and refinancing exposure.

### 1. Historical Credit Metrics (2023–2025)

The analysis evaluates leverage, interest coverage and
adjusted free cash flow generation over three fiscal years.

| Credit Metric | 2023A | 2024A | 2025A |
|---|---:|---:|---:|
| Gross Debt / EBITDA | 3.38x | 4.02x | 3.07x |
| Net Debt / EBITDA | 2.63x | 3.04x | 2.38x |
| EBITDA Interest Coverage | 8.15x | 6.68x | 8.96x |
| Adjusted FCF / Gross Debt | 23.17% | 24.22% | 24.98% |

![Historical Credit Metrics](historical_credit_metrics.png)

**Key takeaway:** Coca-Cola's leverage and interest coverage
ratios improved significantly in 2025 compared with 2024,
primarily reflecting stronger reported operating earnings,
despite an increase in absolute debt levels.

### 2. Debt Maturity Schedule

The debt maturity analysis identifies upcoming contractual
debt repayments and potential refinancing requirements.

![Debt Maturity Schedule](debt_maturity_schedule.png)

![Debt Maturity Profile](debt_maturity_profile.png)

- Total scheduled maturities (2026–2030): $17.48bn
- Peak maturity year: 2027
- Debt maturing in 2027: $4.82bn
- Share of five-year maturities: 27.56%

The maturity profile highlights 2027 as the largest
potential refinancing window within the period analyzed.

### 3. Hypothetical Bond Refinancing

To illustrate a practical Debt Capital Markets application,
the model simulates the refinancing of the 2027 debt
maturities through a hypothetical bond issuance.

| Refinancing Assumption | Value |
|---|---:|
| Bond Issuance Size | $4.817bn |
| Bond Tenor | 10 years |
| Risk-Free Rate | 4.18% |
| Credit Spread | 65 bps |
| Indicative Coupon Rate | 4.83% |
| Annual Coupon Payment | $232.66m |

![Bond Refinancing Analysis](refinancing_analysis.png)

The simulation assumes full refinancing, issuance at par
and no transaction fees, using historical benchmark rates.

### 4. Refinancing Rate Sensitivity

A sensitivity analysis measures how changes in borrowing
rates affect the annual coupon cost of the new bond.

![Refinancing Rate Sensitivity](refinancing_rate_sensitivity.png)

| Scenario | Low Rate | Base Case | High Rate |
|---|---:|---:|---:|
| Rate Shock | -100 bps | 0 bps | +100 bps |
| Coupon Rate | 3.83% | 4.83% | 5.83% |
| Annual Coupon ($m) | 184.49 | 232.66 | 280.83 |
| Change vs. Base ($m) | -48.17 | — | +48.17 |

**Key takeaway:** A 100-basis-point increase in borrowing
rates would increase the annual coupon cost by approximately
$48.17 million relative to the base refinancing scenario.

### 5. Credit & DCM Implications

- Financial leverage and debt servicing capacity.
- Debt maturity concentration and refinancing risk.
- Benchmark rates and credit spread decomposition.
- Hypothetical bond structuring and coupon estimation.
- Interest rate sensitivity and funding cost exposure.

### Sources & Limitations

- Coca-Cola FY2025 Form 10-K.
- Coca-Cola annual earnings releases.
- Federal Reserve Economic Data (FRED).
- Historical financial statements and model assumptions.

The refinancing analysis is an independent educational
simulation based on historical market inputs. It does not
represent an announced Coca-Cola bond issuance or a forecast
of 2027 financing conditions.

## Model Limitations

- Retrospective valuation using information published after
  the December 31, 2025 reference date.
- High sensitivity to terminal value assumptions.
- Book values used as proxies for certain non-operating assets.
- Debt classified as held for sale excluded from gross debt.
- IRS tax litigation exposure not separately modeled.
- Hypothetical bond refinancing based on historical market inputs.
- Scenario comparison values require refreshing after input changes.

This project was developed independently for educational
and professional portfolio purposes.

## Author
Pierre Yvenel STEPHAN — Corporate Finance Student, SKEMA Business School.

This project is conducted for educational purposes.
