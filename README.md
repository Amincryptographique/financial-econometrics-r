# Financial Econometrics in R — CAPM, APT & Quantile Regression

**EDHEC Business School — Econometrics, 2024**

Two empirical asset-pricing studies on French large caps (CAC 40 constituents), using monthly data and R.

---

## 1. TotalEnergies & L'Oréal — CAPM, APT and diagnostic tests

📄 [Full R notebook with outputs (PDF)](01_capm-apt-totalenergies-loreal/notebook_R_Diker.pdf) · 📊 [Dataset](01_capm-apt-totalenergies-loreal/data/dataset_econometrie_f1.xlsx)

**Data:** monthly series from January 2014 to March 2024: TotalEnergies, L'Oréal and CAC 40 prices, French industrial production index, inflation, money supply, 2-year and 10-year OAT yields.

**Methodology**
- Log returns and excess returns over the 2-year OAT
- **CAPM** estimation by OLS for each stock
- **APT-style multifactor model**: market + industrial production + inflation + money supply, with joint hypothesis test (`linearHypothesis`) and ANOVA
- **Quantile regression** (τ = 0.1 … 0.9) to study how market sensitivity changes across the return distribution
- **Diagnostic tests:** Breusch-Pagan (heteroskedasticity), Durbin-Watson and Breusch-Godfrey (autocorrelation), Jarque-Bera (normality), robust standard errors

**Key results**

| | Beta (CAPM) | Alpha (monthly) | R² |
|---|---|---|---|
| TotalEnergies | 0.92*** | n.s. | 0.38 |
| L'Oréal | 0.61*** | +0.72%** | 0.36 |

- L'Oréal is a **defensive stock** (β ≈ 0.6) and shows a statistically significant positive alpha over the period.
- In the APT model, only the **market factor** is significant. Macro factors add almost no explanatory power (inflation is only significant at 10%).
- No heteroskedasticity (BP p = 0.20) and no autocorrelation (DW = 2.09, BG p = 0.90), but residuals are **not normal** (Jarque-Bera p = 0.01), with fat tails (kurtosis ≈ 4.1).

---

## 2. LVMH, AXA & BNP Paribas — CAPM and quantile regression

📓 [R notebook](02_capm-quantile-regression-lvmh-axa-bnp/econometrics_project.ipynb)

**Methodology:** CAPM by quantile regression, APT-style model for LVMH (market, industrial production, inflation, term spread), Newey-West and HC1 robust standard errors, residual diagnostics.

**Key results**
- Median betas: **LVMH ≈ 1.07, AXA ≈ 1.35, BNP ≈ 1.74**. The banking and insurance stocks are much more sensitive to the market than the luxury stock.
- BNP's beta is highest in the **lower tail** (β ≈ 2.0 at τ = 0.1): its losses are amplified in market downturns.
- For LVMH, the market factor explains most of the returns (β = 1.04***). Macro factors are not significant, and residuals pass the heteroskedasticity, autocorrelation and normality tests.

*Note: the original dataset for this part (`Project_dataset.xls`) was provided by the course and is not included.*

---

**Tools:** R — `lmtest`, `sandwich`, `car`, `quantreg`, `moments`, `fBasics`, `stargazer`, `readxl`
