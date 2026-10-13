# Nelson-Siegel / Diebold-Li Treasury ETF Rotation Strategy

A systematic strategy that rotates across seven U.S. Treasury ETFs using yield curve signals. Each month it fits a Nelson-Siegel curve to Treasury par yields, forecasts the curve one month ahead with a Diebold-Li VAR(1), and tilts the portfolio toward ETFs that look cheap relative to the curve and are forecast to benefit from the next move in rates.

Over 2008 to 2024 the top-3 version returned 3.84% a year with a Sharpe ratio of 0.392, against 2.37% and 0.290 for an equal-weight portfolio of the same ETFs. The Jobson-Korkie test does not find that Sharpe difference statistically significant over the full period (p = 0.33).

## Method

**Data.** Daily Treasury par yields from FRED at 2, 3, 5, 7, 10, 20 and 30 years, resampled to month-end, and ETF prices from Yahoo Finance for SHV, SHY, IEI, IEF, TLH, TLT and EDV. After alignment there are 204 months, from January 2008 to December 2024.

**Curve fitting.** Following Diebold and Li (2006), the three Nelson-Siegel factors (level β₀, slope β₁, curvature β₂) are estimated each month by cross-sectional OLS with λ fixed at 0.0609. The condition number of the slope and curvature regressors is 6.64, below the threshold of 10 from Annaert et al. (2010), so multicollinearity is not a concern. The residual at each ETF's effective maturity, observed yield minus fitted yield, is the mispricing signal.

**Forecasting.** The three factors are modeled jointly as a VAR(1) on an expanding window. The first 36 months initialize the model, which leaves 168 months of out-of-sample forecasts. The forecast change in each factor, multiplied by that factor's loading at each ETF's maturity, gives the directional signal.

**Portfolio.** The final signal blends mispricing and direction equally, with the directional part weighted 60/20/20 toward slope. Two weighting schemes are tested: signal-proportional weights across all seven ETFs, and equal weights on the top three. Weights are lagged one month, so the signal at month t sets the portfolio held during month t+1.

## Results

| Strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Top-3 | 3.84% | 9.79% | 0.392 | −26.55% |
| Signal-proportional | 2.79% | 8.52% | 0.328 | −25.75% |
| Equal weight | 2.37% | 8.17% | 0.290 | −28.76% |

Run on its own, each signal shows where the value comes from. The Diebold-Li directional signal alone has a Sharpe ratio of 0.349, while the Nelson-Siegel mispricing signal alone has 0.169, worse than equal weight. Among single-factor forecasts, slope is strongest (Sharpe 0.402), and level and curvature add little over equal weight. That result is the reason for the 60/20/20 tilt toward slope.

The strategy does best when rates move in a clear direction. Over 2018 to 2021, which covers the 2019 Fed rate cuts and the 2020 COVID shock, the top-3 portfolio returned 10.23% a year with a Sharpe ratio of 1.094, against 4.09% and 0.590 for equal weight.

## Run it

```bash
pip install numpy pandas scipy statsmodels yfinance matplotlib
mkdir -p data && mv DGS*.csv data/
jupyter notebook "Nelson-Siegel_Diebold-Li_VAR_Bond_ETF_Strategy_organized (2).ipynb"
```

The notebook reads the FRED yield files from `data/`, and ETF prices download from Yahoo Finance at run time.

## Team

Built for FINA 6339 Quantitative Portfolio Management at Northeastern University (Spring 2026) by Miles Choquette, Luan Ferreira de Souza, Luka Gabadadze, Jingying Gao and Zhe Chen.

## References

Diebold, F.X. and Li, C. (2006). "Forecasting the Term Structure of Government Bond Yields." *Journal of Econometrics*, 130(2), 337–364.

Nelson, C.R. and Siegel, A.F. (1987). "Parsimonious Modeling of Yield Curves." *Journal of Business*, 60(4), 473–489.
