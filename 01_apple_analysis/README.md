# Apple Stock Market Analysis

## Objective
Explore statistical properties of Apple (AAPL) daily returns 
and test the normal distribution hypothesis.

## Key Finding
Real market returns have **fat tails** (kurtosis = 13.33 vs 0 for normal).  
A -9.7% daily drop should occur once every **7346 years** under normality — 
yet it happened in April 2025.

## Methods
- Log-return calculation
- Jarque-Bera normality test
- Historical volatility (annualized)

## Tools
Python · pandas · numpy · scipy · matplotlib · yfinance

## Results
| Metric | Value |
|--------|-------|
| Annual volatility | 31.42% |
| Kurtosis | 13.33 |
| Worst day | -9.70% |
| Normal distribution? | NO (p-value ≈ 0) |