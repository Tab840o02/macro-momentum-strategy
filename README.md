# Trading Macro Momentum: A Dynamic Asset Allocation Strategy

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

This project constructs a **composite macro momentum signal** from four publicly available FRED time series and translates it into a fully-backtested, monthly-rebalanced long/short Tactical Asset Allocation (TAA) strategy across U.S. equities and 10-year Treasury bonds (1992–2025, 408 monthly observations).

---

## Signal Construction

### Indicator Selection

Four FRED series are chosen to cover distinct business-cycle dimensions while minimising revision risk:

| Series | FRED ID | Economic Dimension | Publication Lag |
|--------|---------|--------------------|-----------------|
| University of Michigan Consumer Sentiment | `UMCSENT` | Household income & employment expectations (≈70% of GDP) | 2 months (UofM embargo) |
| Philadelphia Fed Manufacturing Outlook | `GACDFSA066MSFRBPHI` | Leading ISM proxy, never revised | 1 month |
| Chicago Fed National Activity Index | `CFNAI` | 85-indicator hard-data composite, revised monthly | 2 months (publication + revision buffer) |
| Initial Claims 4-Week MA (inverted) | `IC4WSA` | Near-zero revision risk; inverted so falling claims = positive signal | 1 month |

### Transformation Pipeline

Each series undergoes four sequential steps before aggregation:

1. **Publication lag** — Series shifted by per-series lag so that signals at month-end $t$ use only data confirmed as of $t-1$ (or $t-2$ for CFNAI). Zero look-ahead bias.
2. **12-month trailing MA deviation** — Subtracts a rolling 12-month mean to convert levels to *momentum deviations*, isolating acceleration/deceleration rather than absolute level.
3. **36-month rolling z-score** — Standardises each deviation across incompatible scales (% vs. index points vs. thousands of claims), enabling meaningful equal-weight aggregation.
4. **Equal-weight average** — Composite requires at least 3-of-4 series; no differential weighting (which would introduce in-sample optimisation bias).

### Ablation & Lag-Sensitivity Analysis

Re-running the pipeline with a uniform +2-month extra lag yields correlation = 0.561 and MAD = 0.490 z-score units — revealing that the 12-month MA-deviation step introduces higher-than-expected reactivity to recent data. Ablation identifies **Initial Claims** as the most temporally reactive component (∆MAD = +0.076 when dropped), while CFNAI's conservative 2-month lag insulates it most (∆MAD = +0.006).

---

## Trading Strategy & Key Findings

### Portfolio Construction

- **Universe:** S&P 500 (equities) + synthetic 10-year Treasury bond (approximated from `DGS10` yield changes, duration ≈ 9)
- **Risk-free rate:** 3-month T-bill (`DTB3`), lagged one month
- **Weight sizing:** EWMA volatility targeting with a 36-month half-life

$$w_{i,t} = \text{clip}\!\left(\frac{\text{signal}_t}{\sigma_{i,t}^{\text{EWMA}}},\, -1,\, +1\right)$$

- **Backtest start:** January 1992 (first valid composite + both asset returns)
- **Transaction costs:** 10 bps one-way per unit of absolute position change

### Performance Summary (1992–2025)

| Strategy | Ann. Return | Ann. Vol | Sharpe | Max DD |
|----------|-------------|----------|--------|--------|
| Macro composite (gross) | 1.14% | 7.09% | 0.196 | −24.72% |
| Macro composite (net, 10 bp) | 0.61% | 7.10% | 0.121 | −26.55% |
| Macro +2m lag (net) | 2.23% | 6.40% | 0.349 | −17.04% |
| Equity leg only (net) | 1.97% | 9.24% | 0.214 | −36.32% |
| Bond leg only (net) | −1.28% | 6.65% | −0.151 | −53.55% |
| S&P 500 buy-and-hold | 4.82% | 14.70% | 0.396 | −66.41% |

### Key Research Findings

1. **Structural bond-leg misfit.** The bond strategy systematically shorts bonds during economic expansions (positive macro signal) — but this is precisely when the Fed raises rates and yields rise, generating *negative* bond returns. The bond leg's Sharpe of −0.151 reflects this structural misalignment between the macro signal's direction and bond risk premia.

2. **Leverage cap makes EWMA binary.** The ±1 weight cap binds in **59.3% (equity) and 69.9% (bond)** of months. Each signal zero-crossing triggers a full reversal (≈200% round-trip notional). The continuous EWMA risk model can only influence position size during the minority of months when the uncapped weight lies strictly between −1 and +1 — making the strategy functionally a directional bet conditioned on the signal's sign rather than a smooth risk overlay.

3. **Regime asymmetry → long-only overlay recommendation.** Splitting by the lagged signal:
   - **Positive-signal months (expansions):** Sharpe = **+0.689** (n = 196)
   - **Negative-signal months (contractions):** Sharpe = **−0.313** (n = 211)

   Macro composites lag price repricing during sharp sell-offs, entering short positions *after* the drawdown and absorbing the subsequent relief rally. **The practical recommendation is to implement as a long-only overlay** — scaling up equity exposure when the composite is positive, reverting to benchmark when negative.

4. **Transaction cost drag.** Average monthly one-way turnover = 43.9%. At 10 bps, annualised cost drag = 0.53% p.a. — a **38% haircut to the gross Sharpe** (0.196 → 0.121). Break-even one-way cost is ≈ 1.3 bps.

---

## Factor Attribution

Monthly excess strategy returns are regressed on three factors with Newey-West HAC standard errors (12 lags):

$$r_t^{\text{strat}} - r_{f,t} = \alpha + \beta_{\text{MKT}}\,\text{MKT}_t + \beta_{\text{BOND}}\,\text{BOND}_t + \beta_{\text{MOM}}\,\text{MOM}_t + \varepsilon_t$$

| Factor | Construction |
|--------|--------------|
| **MKT** | S&P 500 log excess return |
| **BOND** | Synthetic 10Y Treasury log excess return |
| **MOM** | 12-1 month Jegadeesh-Titman momentum on S&P 500 (cumulative return months −12 to −2, applied at month −1) |

**Key finding:** The strategy's MOM beta = **+0.037 (t = 0.37)** — confirming near-perfect orthogonality between macro momentum and price-based time-series momentum (Moskowitz, Ooi & Pedersen 2012). This makes the strategy a genuine diversifier in a multi-factor portfolio. Rolling 36-month alpha is highest during 2001–2003 and 2008–2011, when macro signals consistently led asset-price reflation.

---

## Repository Structure

```
Macro-Momentum-Strategy/
├── Macro_Momentum_Trading_Strategy.ipynb   # Full pipeline: signal, strategy, attribution
├── Macro_Momentum_Research_Report.pdf      # Research report (cleaned PDF)
├── Macro_Momentum_Research_Report.md       # Research report (Markdown)
├── requirements.txt
└── README.md
```

> **API Keys:** The notebook fetches macro data via `fredapi`. You will need a free FRED API key from [fred.stlouisfed.org](https://fred.stlouisfed.org/docs/api/api_key.html). Set it as the `FRED_API_KEY` environment variable or paste it directly into the setup cell.

---

## Dependencies

Install with `pip install -r requirements.txt` or manually:

```bash
pip install pandas numpy scipy matplotlib statsmodels fredapi yfinance openpyxl
```

| Library | Purpose |
|---------|---------|
| `pandas` | Data manipulation and time-series handling |
| `numpy` | Numerical computation |
| `scipy` | Statistical tests and utilities |
| `matplotlib` | Plotting and visualisation |
| `statsmodels` | OLS regression, Newey-West standard errors |
| `fredapi` | FRED API client for macroeconomic data |
| `yfinance` | S&P 500 price data download |
| `openpyxl` | Optional: Excel export utilities |

---

## Running the Notebook

```bash
git clone https://github.com/Tab840o02/Macro-Momentum-Strategy.git
cd Macro-Momentum-Strategy

# Set your FRED API key
export FRED_API_KEY="your_key_here"      # Linux/Mac
$env:FRED_API_KEY = "your_key_here"      # Windows PowerShell

pip install -r requirements.txt
jupyter notebook Macro_Momentum_Trading_Strategy.ipynb
```

---

## References

- Ferson, W.E. and Harvey, C.R. (1991). *The variation of economic risk premiums*. Journal of Political Economy, 99(2), 385–415.
- Frazzini, A., Israel, R. and Moskowitz, T.J. (2013). *Trading costs of asset pricing anomalies*. Fama-Miller Working Paper, University of Chicago.
- Giannone, D., Reichlin, L. and Small, D. (2008). *Nowcasting: The real-time informational content of macroeconomic data*. Journal of Monetary Economics, 55(4), 665–676.
- Jegadeesh, N. and Titman, S. (1993). *Returns to buying winners and selling losers: Implications for stock market efficiency*. Journal of Finance, 48(1), 65–91.
- Koijen, R.S.J., Moskowitz, T.J., Pedersen, L.H. and Vrugt, E.B. (2018). *Carry*. Journal of Financial Economics, 127(2), 197–225.
- Moskowitz, T.J., Ooi, Y.H. and Pedersen, L.H. (2012). *Time series momentum*. Journal of Financial Economics, 104(2), 228–250.

---

## License

MIT — see [LICENSE](LICENSE) for details.
