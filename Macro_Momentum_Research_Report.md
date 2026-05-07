# Trading Macro Momentum: A Dynamic Asset Allocation Strategy

> **Abstract.** This paper constructs a composite macro momentum signal from four publicly available FRED
> series — University of Michigan Consumer Sentiment (UMCSENT), Philadelphia Fed Manufacturing Outlook,
> CFNAI, and Initial Claims 4-Week MA (IC4WSA, inverted) — and translates it into a monthly long/short
> cross-asset strategy spanning equities (S&P 500) and synthetic 10-year Treasury bonds (1992–2025).
> The transformation pipeline applies per-series publication lags, 12-month MA-deviation, and 36-month
> rolling z-scoring before equal-weight aggregation. The strategy delivers a gross Sharpe of 0.196 over
> 408 monthly observations but suffers from a structurally misfit bond leg and a hard leverage cap that
> renders the EWMA risk model largely binary. Regime analysis reveals a Sharpe of +0.689 in expansion
> months vs. −0.313 in contraction months, strongly motivating a long-only overlay implementation.
> The strategy is near-orthogonal to time-series price momentum (MOM beta = +0.037, t = 0.37).

---

## 1. Signal Construction
(a) Variable Selection. 
We build a composite macro momentum signal from four FRED series, each capturing a distinct business-
cycle dimension while minimising revision risk. University of Michigan Consumer Sentiment (UMCSENT) 
reflects household income and jobs expectations (≈70% of GDP); surveys are never revised, but FRED’s 
UofM embargo enforces a 2-month total lag. Philadelphia Fed Outlook (Philly Fed) leads national ISM by 
2–3 weeks, never revised, 1-month lag. CFNAI aggregates 85 hard-data indicators but is revised monthly, 
requiring a 2-month lag (publication + revision buffer). Initial Claims 4-week MA (IC4WSA), inverted — 
weekly admin data, near-zero revision risk, 1-month lag; inverted so falling claims enter with a positive sign. 
(b) Transformation Pipeline. 
Each series undergoes four steps: (1) apply publication lag; (2) subtract a rolling 12-month trailing mean — 
converting levels to momentum deviations; (3) rolling 36-month z-score, standardising across incompatible 
scales; (4) equal-weight average (minimum 3 of 4 series). Equal weighting is deliberate: the series were 
chosen for economic diversity, not relative performance — differential weighting would require in-sample 
optimisation and introduce look-ahead bias. 
(c) Lag Test and Ablation. 
Re-running the pipeline with a uniform +2-month extra lag and comparing to the base signal yields 
correlation = 0.561 and MAD = 0.490 z-score units — unexpectedly high reactivity. The mechanism is subtle: 
subtracting the 12-month trailing mean removes the structural level but also introduces a high-frequency 
marginal effect — the current deviation changes not only because the new data point arrives, but because the 
oldest point drops out of the rolling window. For Initial Claims — a weekly series resampled monthly that 
can shift sharply in a single report — this rolling subtraction amplifies rather than smooths timing sensitivity: 
a 2-month shift in availability changes both the latest data point and the 12-month window boundary, 
producing materially different deviations and a materially different composite z-score. Ablation (dropping 
each series from both composites and measuring ΔMAD) confirms Initial Claims as the most time-sensitive 
ingredient: removing it widens the inter-signal gap by +0.076. CFNAI shows the smallest increment 
(+0.006), already insulated by its conservative 2-month lag. 
## 2. Trading Strategy
(a) Implementation and Performance. 
Positions are sized as 
 
where SR targets are 0.40 (equities) and 0.30 (bonds), γ = 1, and σ̂ is EWMA annualised vol (36-month half-
life). Over the full backtest (1992:01–2025:12, 408 months), the composite earns a gross Sharpe of 0.196 
(net: 0.121 after 10 bps one-way costs). The equity leg drives all value (net SR 0.214); the bond leg detracts 
(SR −0.151). This is a structural misfit rooted in macro economics: a positive composite signal implies 
economic expansion — rising output, rising inflation expectations, and consequently rising nominal yields. 
Rising yields crush bond prices (modified duration ≈8.5 years), yet the strategy simultaneously holds a long 
bond position. The equity leg earns from expansion; the bond leg loses from the same impulse. Rather than 
diversifying, the two legs partially offset each other, structurally capping the strategy’s Sharpe below what a 
pure equity overlay would achieve. 
(b) Baseline Comparison. 
A yield-curve slope signal (10Y–3M, identically z-scored) earns gross SR −0.198 and net SR −0.218 — 
destroying value on both measures. Post-2010 persistent inversion generated sustained short-equity signals

---

that were systematically wrong for over a decade. The multi-variable composite, drawing on surveys and 
labour data rather than rates, substantially outperforms this single-variable financial proxy. 
(c) Turnover, Costs and Cap Binding. 
Average monthly one-way turnover is 43.9% (equity 43.3%, bond 44.5%), driven by cap binding: the ±1 
weight cap binds in 59.3% (equity) and 69.9% (bond) of months. Each zero-crossing triggers a full reversal 
from +1 to −1 — a ≈200% notional round-trip regardless of the signal’s underlying magnitude. The ±1 cap 
effectively converts the EWMA-scaled continuous weight into a binary switch: the volatility-targeting model 
can only influence position size during the minority of months when the uncapped weight lies strictly between 
−1 and +1. With the cap binding in 59–70% of months, the EWMA risk model is largely vestigial — the 
strategy is not an adaptive risk overlay but functionally a directional bet conditioned on the signal’s sign. At 
10 bps, annualised cost drag is 0.53% p.a. — a 38% haircut to gross Sharpe (0.196 → 0.121). 
(d) Regime Analysis. 
Splitting returns by the lagged signal reveals stark asymmetry: Sharpe = +0.689 in positive-signal months (n 
= 196) vs. −0.313 in negative-signal months (n = 211). The practical implication is unambiguous: 
implement as a long-only overlay. Macro composites lag price repricing in sharp sell-offs, entering short 
positions after the drawdown and then absorbing relief rallies. A long-only version captures the 0.689-Sharpe 
expansion phase while eliminating the contraction drag. 
## 3. Return Attribution
(a) Macro vs. Price Momentum. 
Time-series price momentum (12-1) extrapolates recent prices at weekly-to-monthly frequency; our 
composite reflects 12-month trailing macro deviations that turn over quarters to years. At every business-
cycle turning point they are structurally opposed. The empirical MOM beta is 0.037 (t = 0.37) — 
indistinguishable from zero, confirming near-perfect orthogonality. Corr(MKT, MOM) = 0.037. This makes 
the combination of price and macro momentum genuinely diversifying across business-cycle phases. 
(b) Conditional Beta and the 60/40 Investor. 
Full-sample MKT beta = −0.092 (t = −1.34), appearing defensive. Conditional decomposition resolves the 
puzzle: β_MKT = +0.372 in expansion (signal > 0) vs. −0.426 in contraction. BOND beta mirrors this: +0.391 
/ −0.452. The two regimes cancel unconditionally. This strategy is a macro beta overlay — procyclical by 
design — not a hedge. A 60/40 investor seeking tail-risk diversification should pair it with long-only trend-
following, which is structurally short equities in prolonged contractions. 
(c) Alpha Analysis. 
Newey-West HAC (6 lags) regression alpha = 1.17% p.a. (t = 0.72, p = 0.469, R² = 0.037). Economically 
non-trivial but statistically indistinguishable from zero. The yield-curve baseline delivers α = −1.63% p.a.  (t 
= −0.90), reinforcing the composite’s relative value. The R² = 0.037 is the central obstacle: the factor model 
explains only 3.7% of strategy variance, leaving residual tracking error nearly as large as total strategy 
volatility. This contrasts sharply with an equity-premium regression (where R² ≈ 1.0 and small samples 
suffice to pin down alpha precisely). Here, the standard error of monthly alpha scales with σ · √(1−R²) / √T, 
making each month of macro-strategy data statistically equivalent to roughly 0.04 months of equity-premium 
data. With 408 months and vol = 7.1%, detecting a true 1.17% alpha at 80% power requires ≈30 additional 
years. The evidence is consistent with genuine but modest macro-timing value, neither certifiable nor 
refutable from one historical sample.

---

## References
Ferson, W.E. and Harvey, C.R. (1991). The variation of economic risk premiums. Journal of Political Economy, 99(2), 385–415. 
Frazzini, A., Israel, R. and Moskowitz, T.J. (2013). Trading costs of asset pricing anomalies. Fama-Miller Working Paper, University 
of Chicago. 
Giannone, D., Reichlin, L. and Small, D. (2008). Nowcasting: The real-time informational content of macroeconomic data. Journal 
of Monetary Economics, 55(4), 665–676. 
Jegadeesh, N. and Titman, S. (1993). Returns to buying winners and selling losers: Implications for stock market efficiency. 
Journal of Finance, 48(1), 65–91. 
Koijen, R.S.J., Moskowitz, T.J., Pedersen, L.H. and Vrugt, E.B. (2018). Carry. Journal of Financial Economics, 127(2), 197–225. 
Moskowitz, T.J., Ooi, Y.H. and Pedersen, L.H. (2012). Time series momentum. Journal of Financial Economics, 104(2), 228–250.

---

± 
− 
− 
× 
× 
− 
## Appendix — Tables and Figures 
 
**Table 1**: Performance summary, 1992:01–2025:12 (408 monthly observations). All returns are 
monthly excess of the risk-free rate (FRED DTB3, lagged one month) and are log-compounded. Transaction 
costs: 10 bps one-way per unit of absolute position change. “Gross” excludes all costs; “net 10 bp” deducts 
transaction costs. EWMA volatility uses a 36-month half-life. Weights capped at 1 per leg; combined strategy 
is the equal-weight average of equity and bond legs. S&P 500 B&H is the raw log excess return of the 
index. All Sharpe ratios are annualised (mean/std ×
√
12). 
 
Strategy 
Ann. Return 
Ann. Vol 
Sharpe 
Max DD 
Calmar 
Sortino 
Macro composite (gross) 
1.14% 
7.09% 
0.196 
−24.72% 
0.046 0.324 
Macro composite (net, 10 bp) 0.61% 
7.10% 
0.121 
−26.55% 
0.023 
0.202 
Macro +2m lag (net, 10 bp) 
2.23% 
6.40% 
0.349 
−17.04% 
0.131 
— 
Yield curve slope (gross) 
−1.82% 
7.73% 
−0.198 
−60.43% 
−0.030 
−0.297 
Yield curve slope (net, 10 bp) −1.97% 
7.74% 
−0.218 
−62.17% 
−0.032 
−0.328 
Equity leg only (net) 
1.97% 
9.24% 
0.214 
−36.32% 
0.054 — 
Bond leg only (net) 
−1.28% 
6.65% 
−0.151 
−53.55% 
−0.024 
— 
S&P 500 buy-and-hold 
4.82% 
14.70% 
0.396 
−66.41% 
0.073 
0.505 
 
 
**Table 2**: Return attribution: custom 3-factor OLS regression. Monthly excess strategy returns 
regressed on: MKT (S&P 500 log excess return); BOND (synthetic 10Y Treasury excess return); MOM (12-1 
Jegadeesh–Titman momentum on S&P 500: cumulative log return t 13 to t 2, divided by 12 to express at 
monthly scale). Standard errors: Newey-West HAC, 6 lags. Sample: 408 months, 1992:01–2025:12. Annualised 
alpha = monthly α  12 100. S&P 500 B&H regression included as a sanity check: near-unity MKT beta and 
near-zero residuals confirm the factor is correctly constructed. 
 
Strategy 
α ann. (%) 
t(α) 
p(α) 
βˆMKT βˆBOND 
βˆMOM R2 
Macro (net 10 bp) 
1.17 
0.72 
0.469 
−0.092 −0.023 
+0.037 
0.037 
Yield curve (net 10 bp) −1.63 
−0.90 
0.369 
−0.019 −0.054 
+0.023 
0.004 
S&P 500 B&H 
≈ 0 
7.37 
< 0.001 +1.000 −0.000 
+0.000 
1.000 
 
 
**Table 3**: Conditional beta analysis. Strategy excess returns regressed on MKT, BOND and MOM separately 
within macro-signal regimes. The signal at month t determines the weight that earns the return at t + 1; regimes 
are defined by the lagged signal value. Standard errors: Newey-West HAC, 6 lags. The sign reversal in βˆMKT 
and βˆBOND (+0.372 in expansion vs. 0.426 in contraction) confirms the weight formula is correctly toggling 
directional factor exposures across regimes; the near-zero unconditional beta arises because the two regimes 
cancel over the full sample. 
 
Regime 
n 
α ann. (%) 
βˆMKT 
βˆBOND 
βˆMOM 
Sharpe 
 
Signal > 0 (expansion) 
0.22 
+0.372 
+0.391 
+0.027 
0.689 
Signal < 0 (contraction) 211 
0.49 
−0.426 
−0.452 
−0.044 
−0.313 
Full sample 
1.17 
−0.092 
−0.023 
+0.037 
0.121

---

**Table 4**: Lag test and ablation summary. The base composite applies publication lags of 1m (surveys, 
IC4WSA) and 2m (CFNAI). The extra-lagged variant adds a uniform +2m to all series. Low correlation (0.561) 
and non-trivial MAD (0.490) reveal that the MA-deviation step introduces higher-than-expected reactivity to recent 
data. The ablation column (∆MAD) measures the change in MAD when each series is dropped from both 
composites simultaneously. A positive ∆MAD means removing that series widens the gap — it was actively 
helping keep the two signals aligned. The largest positive ∆MAD identifies the most temporally reactive series: 
Initial Claims (IC4WSA, +0.076). CFNAI shows the smallest increment (+0.006), consistent with its 
conservative 2-month lag already insulating it from timing sensitivity. 
 
Diagnostic 
Value 
 
Correlation (base vs. +2m lag) 
0.561 
Mean absolute deviation (MAD) 
0.490 
 
Ablation: ∆MAD when each series dropped from both composites 
Drop IC4WSA (Initial Claims) 
+0.076 
Drop UMCSENT (UofM Sentiment) 
+0.039 
Drop GACDFSA (Philly Fed) 
+0.031 
Drop CFNAI 
+0.006 
 
**Table 5**: Turnover, cap binding, and conditional Sharpe statistics for the base macro composite strategy 
(net, 10 bps one-way). 
 
Metric 
Value 
 
Turnover (average monthly one-way) 
SP500 leg
43.26% 
BOND10Y leg
44.52% 
Combined
43.89% 
Annualised cost drag (10 bp one-way) 0.53% p.a. 
Leverage cap binding (fraction of months at | w | = 1) 
SP500 leg 
59.3% 
BOND10Y leg 
69.9% 
 
Conditional Sharpe (net returns) 
Signal > 0 (n = 196, expansion) 
0.689 
Signal < 0 (n = 211, contraction) 
−0.313 
Full sample (n = 408) 
0.121

---

**Figure 1**: Composite macro momentum signal with NBER recession shading (1991:12– 2025:12). Top panel: aggregated 
equal-weighted z-score composite; blue shading = signal > 0 (expansion), teal 
= signal < 0 (contraction); grey bands = NBER recession periods. Bottom panel: individual component z-scores 
(UofM Sentiment, Philly Fed, CFNAI, Claims_inv). The composite turns sharply negative before and during 
the 2001 and 2008–09 recessions (100% and 80% negative months respectively) but lags the 2020 COVID shock 
(55.6% negative) — consistent with the survey and claims data processing the abrupt single-quarter contraction 
with a multi-month delay. Signal mean = −0.083; std = 0.781; range = [−4.90, +2.06].

---

**Figure 2**: Strategy performance: cumulative excess wealth, directional weight, and drawdown (1992:01–2025:12). 
Top panel: cumulative compounded excess returns (log scale) for macro composite net, yield-curve baseline net, and S&P 
500 B&H. Middle panel: effective SP500 directional weight over time, illustrating cap-binding events (weight snapping 
to 1, which occur in 59.3% of months). Bottom panel: drawdown paths; macro strategy max drawdown = 26.6% vs. S&P 
500 B&H = 66.4%, demonstrating downside protection despite the modest unconditional Sharpe.

---

**Figure 3**: Return attribution charts. Left: annualised alpha bar chart with Newey-West t-statistics for macro 
composite (net), yield-curve baseline, and S&P 500 B&H. Right: factor beta heatmap (MKT, BOND, MOM) by strategy; 
the near-zero MOM loading (+0.037, t = 0.37) confirms near-orthogonality between macro momentum and price 
momentum (Corr(MKT, MOM) = 0.037). Rolling 36-month alpha panel shows the macro strategy’s alpha is episodic, 
highest during 2001–2003 and 2008–2011 when macro signals consistently led asset-price reflation.

---

## References

- Ferson, W.E. and Harvey, C.R. (1991). *The variation of economic risk premiums*. Journal of Political Economy, 99(2), 385–415.
- Frazzini, A., Israel, R. and Moskowitz, T.J. (2013). *Trading costs of asset pricing anomalies*. Fama-Miller Working Paper, University of Chicago.
- Giannone, D., Reichlin, L. and Small, D. (2008). *Nowcasting: The real-time informational content of macroeconomic data*. Journal of Monetary Economics, 55(4), 665–676.
- Jegadeesh, N. and Titman, S. (1993). *Returns to buying winners and selling losers: Implications for stock market efficiency*. Journal of Finance, 48(1), 65–91.
- Koijen, R.S.J., Moskowitz, T.J., Pedersen, L.H. and Vrugt, E.B. (2018). *Carry*. Journal of Financial Economics, 127(2), 197–225.
- Moskowitz, T.J., Ooi, Y.H. and Pedersen, L.H. (2012). *Time series momentum*. Journal of Financial Economics, 104(2), 228–250.
