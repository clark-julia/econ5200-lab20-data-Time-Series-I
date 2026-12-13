# econ5200-lab20-data-Time-Series-I
# Time Series Diagnostics and Decomposition

## Objective
I used time series methods to examine seasonal patterns, test stationarity, estimate trend uncertainty, and identify structural changes in economic data.

## Methodology
- Applied STL decomposition to U.S. retail sales from 2000 to June 2026, using log-transformed data to account for seasonal changes relative to the series' overall level.
- Corrected the ADF and KPSS tests on log real GDP by including a trend in both tests.
- Used MSTL to separate daily and weekly seasonal patterns in simulated hourly electricity demand.
- Applied a moving block bootstrap with 8-quarter blocks and 200 iterations to estimate uncertainty around the log GDP trend.
- Used PELT to identify structural breaks in GDP growth and tested stationarity separately within each regime.
- Wrote and tested a `regime_tests` function and packaged the methods into `decompose.py`.

## Key Findings
- The seasonal swing in retail sales was much larger in dollar terms in 2025 than in 2000, but the ratio of the 2025 swing to the 2000 swing was 0.90 after using log-transformed data. This showed that the seasonal pattern stayed relatively similar compared with the overall trend.
- The corrected ADF and KPSS tests classified log GDP as non-stationary and GDP growth as stationary. The tests also correctly identified the simulated trend-stationary series as stationary.
- MSTL separated the daily and weekly cycles in hourly demand. Some random variation was incorporated into the estimated daily seasonal pattern rather than remaining in the residuals.
- The moving block bootstrap preserved dependence between consecutive GDP residuals and produced a 90% uncertainty band around the estimated trend.
- PELT identified breaks after 1983-10-01 and 2000-01-01. The first break mainly reflected a change in volatility, while the second reflected a decline in the level of GDP growth. Testing the regimes separately showed that stationarity within individual periods does not mean the underlying economic conditions stayed the same.
- I packaged the completed methods into `decompose.py` for reuse.
