Model Structure
The Excel file contains 8 sheets:

Income Statement — Historical P&L (FY2019–FY2021)
Balance Sheet — Historical assets, liabilities, equity
Cash Flow Statement — Historical operating, investing, financing flows
Free Cash Flow — UFCF build with assumption drivers
Fixed Assets — PP&E roll-forward with CapEx and D&A
Net Working Capital — NWC schedule using DSO, DIO, DPO
WACC — Cost of equity (CAPM) and cost of debt
DCF — Terminal value, PV of FCFs, equity bridge, sensitivity table


Methodology
Free Cash Flow
Unlevered FCF is built as:
EBIT
- Operating Taxes
= NOPAT
+ Depreciation & Amortization
- Capital Expenditures
- Change in Net Working Capital
= Unlevered Free Cash Flow
WACC

Cost of Equity: CAPM using 3.1% risk-free rate, 4.7% market risk premium, 0.70 beta → 6.39%
Cost of Debt: Interest expense / total debt → 2.28% pre-tax, 1.80% after-tax
Capital Structure: 96.6% equity / 3.4% debt
WACC: 6.24%

Terminal Value
Gordon Growth Model with 3.0% terminal growth rate:
Terminal Value = FCF(Year 5) × (1 + g) / (WACC - g)
Equity Bridge
Enterprise Value     $156,027M
+ Cash                   $917M
- Debt                 ($7,491M)
- Minority Interest      ($514M)
= Equity Value       $148,939M
÷ Diluted Shares        444.3M
= Implied Share Price   $335.19

Key Assumptions
AssumptionValueBasisRevenue Growth (Yr 1–2)
10%Historical trend + analyst consensus
Revenue Growth (Yr 3)9%
Gradual deceleration
Revenue Growth (Yr 4)7%
Maturing store base
Revenue Growth (Yr 5)5%
Approaching terminal rate
COGS % of Revenue~87%
3-year historical average
SG&A % of Revenue~8.76%
3-year historical averageTax Rate21%
US corporate rateCapEx % of Beginning PP&E15%
3-year historical average
D&A % of Beginning PP&E7.57%
3-year historical average

Data Sources

Costco 10-K Filings: FY2019, FY2020, FY2021 (SEC EDGAR)
10-Year US Treasury Yield for risk-free rate
Market risk premium based on historical equity risk premium


Skills Demonstrated

Financial statement analysis and normalization
Unlevered DCF modeling with supporting schedules
WACC calculation using CAPM
Working capital modeling with operational drivers (DSO/DIO/DPO)
PP&E roll-forward and CapEx forecasting
Sensitivity analysis
Excel formula best practices (assumption-driven, no hardcoded values in formulas)


Limitations

3-year historical window — a longer dataset would improve accuracy
International segment not modeled separately
Macro factors (inflation, rate changes) not explicitly captured
Sensitivity table reflects base-case assumptions
