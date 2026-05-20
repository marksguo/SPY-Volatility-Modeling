# Volatility Persistence in S&P 500

**Quantitative comparison of OLS, WLS, and robust M-estimation for financial risk modeling**

## Summary
This project analyzes volatility clustering in SPY daily returns (2007–2026, n = 4,861) using three modeling approaches: OLS, Weighted Least Squares, and robust M-estimation.

## Key Finding
Volatility persistence is statistically robust across all methods, but out-of-sample predictive power is weak (test MSE = 1.2e-7). Lagged returns provide no meaningful explanatory value beyond past volatility.

## Tools
- R (tidyverse, caret, MASS)
- RMarkdown for reproducible analysis
- Train/test split validation (70/30)

## Files
- `S-P-Risk-Modeling.Rmd` – Complete reproducible analysis
- `Guo_Volatility_Modeling.pdf` – Formatted report

## Results Summary
| Metric | Result |
|--------|--------|
| Observations | 4,861 |
| Best predictor | Lagged volatility |
| Best model (fit) | WLS (β = 0.39) |
| Out-of-sample MSE | 1.2e-07 |

## Author
[Your Name] – [Your LinkedIn or email]