# econ5200-lab20-time-series
# Time Series Diagnostics and Decomposition

## Objective

I found and fixed mistakes in an analyst's time series work on U.S. retail sales and real GDP, then added methods for separating overlapping cycles, putting an uncertainty band on a trend, and finding structural breaks.

## Methodology

- **Retail sales decomposition (FRED RSXFSN, 2000 to June 2026).** The analyst ran STL on raw dollars. That treats the seasonal swing as a fixed dollar amount no matter how large the trend is, which is an additive model. Retail sales are multiplicative because the seasonal swing grows as sales grow. I ran STL on the log of retail sales instead.
- **Stationarity tests on log real GDP (FRED GDPC1, from 1960).** The analyst ran ADF with no constant or trend ("n") and KPSS with only a constant (the default "c"). Neither test could compare the series against a sloped line, so any trending series would come out non-stationary. I reran both tests with a constant and trend ("ct"). I also ran them on a simulated trend-stationary series to confirm the corrected setup works.
- **Two seasonal cycles.** I used MSTL to separate two cycles in simulated hourly demand.
- **Trend uncertainty.** I put a moving block bootstrap band on the trend of log GDP.
- **Structural breaks.** I used PELT to find breaks in GDP growth. Then I wrote a function that tests each regime between the breaks for stationarity, and I compared the regimes' mean growth and standard deviation.
- **Module.** I packaged the work as `decompose.py`.

## Key Findings

- **Retail sales seasonality:** On raw dollars, the 2025 seasonal swing was 2.18 times the 2000 swing. On the log scale that ratio is 0.90. Most of the apparent growth in seasonality came from the growth in sales, not from a change in the seasonal pattern.
- **GDP stationarity:** With a constant and trend in both tests, log real GDP still reads as non-stationary around a fitted trend line. The ADF p-value is 0.6995, so I can't reject a unit root. The KPSS p-value is 0.0100, so trend-stationarity is rejected. The simulated trend-stationary series now correctly reads as stationary, so the GDP result comes from the data and not from the test setup.
- **Regimes in GDP growth:** PELT found breaks after 1983 Q4 (1983-10-01) and after 2000 Q1 (2000-01-01). All three regimes are stationary, but they behave differently:

| Regime                | Mean quarterly growth | Standard deviation |
|-----------------------|-----------------------|--------------------|
| Up to the first break | 0.86%                 | 1.08               |
| Between the breaks    | 0.88%                 | 0.51               |
| After the second break| 0.55%                 | 1.24               |

  Growth in the middle regime was about the same as in the first, with roughly half the volatility. The last regime has the slowest growth and the highest volatility.
