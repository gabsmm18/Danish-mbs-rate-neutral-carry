# Danish Mortgage Spread

**Harvesting the yield premium of Danish mortgage bonds over government bonds: a rate-neutral relative-value strategy, 1987–2026**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabsmm18/danish-mortgage-spread/blob/main/notebooks/danish_mortgage_spread.ipynb)

## Abstract

Danish mortgage bonds yield more than Danish government bonds. This project studies that premium as a trade: long mortgage bonds, short government bonds, financed in repo. Using monthly Statistics Denmark data from January 1987 to October 2026, it shows that the simple yield spread is not neutral to interest rates: mortgage yields move only 0.59 for every 1.0 move in 10-year government yields (t = 18), so the simple spread trade carries a large hidden rate exposure (correlation of 0.66 with changes in the 10-year yield). Sizing the government leg with a rolling 60-month beta removes this exposure (correlation −0.01) and raises the Sharpe ratio from 0.34 to 0.86. Once rates are hedged, the negative convexity of callable mortgage bonds becomes visible: large rate moves in either direction widen the hedged spread (t = 2.0). The hedged carry mean-reverts with a half-life of about seven months, and scaling the position by its z-score lifts the Sharpe ratio to 1.21. The main risk is a fast rise in rates: in 2022 the hedged strategy lost 6.4% as mortgage bonds extended in duration faster than the backward-looking hedge ratio adjusted.

![Cumulative returns and drawdowns](figures/cumulative_drawdown.png)

*Figure 1. Cumulative returns (top) and drawdowns (bottom), all strategies scaled to 5% annual volatility. Shaded areas mark stress episodes.*

## 1. Motivation

In Denmark, home loans are funded by bonds. When a household takes a mortgage, the mortgage bank issues a bond with the same coupon, maturity and amortisation and sells it to investors; under the balance principle each krone lent is matched by a krone of bonds. The resulting covered-bond market is one of the largest in the world and larger than the Danish government bond market.

Fixed-rate Danish mortgages carry two options for the borrower. They can be prepaid at par at any time, which borrowers do when rates fall; and when rates rise, borrowers can buy their bonds back at the market price below par to reduce their debt. The bond investor is short both options. When rates fall, prices are capped near par; when rates rise, duration extends and prices fall further. The investor therefore suffers when rates move a lot in either direction, which is negative convexity.

The yield pick-up over government bonds compensates for this option, for a small amount of credit and liquidity risk, and for the tendency of the spread to widen in crises. Relative-value funds harvest it with leverage, hedging the level of rates with government bonds or swaps. Similar strategies in US mortgage-backed securities earn positive average returns with occasional large losses (Duarte, Longstaff and Yu, 2007), and MBS spreads have been linked to prepayment risk and the limited capital of arbitrageurs (Gabaix, Krishnamurthy and Vigneron, 2007). This project asks how large the Danish premium is, how to hedge it, and when it fails.

## 2. Data and Methodology

**Data.** Statistics Denmark Statbank API, no key required.

| Series | Source | Coverage |
|---|---|---|
| Mortgage bond yield (redemption yield) | MPK3, code 5500701001 | 1985–2026 |
| 10-year government bond yield | MPK3, code 5500701004 | 1987–2026 |
| Funding rate: 3-month DKK interbank rate, extended with CIBOR, the Nationalbank certificate-of-deposit rate and the discount rate | MPK3 | 1987–2026 |
| Robustness: 30-year callable mortgage bonds and 10-year government bonds | DNRENTM, CRO30Y and CSO10Y | 1987–2012 |

**Return of the position.** With mortgage yield $m$, government yield $g$, funding rate $c$, hedge ratio $\beta$ and spread duration $D$ (5 years), the monthly excess return in % of notional is

$$\text{carry}_t = m_t - \beta_t\, g_t - (1-\beta_t)\, c_t \qquad r_{t+1} = \frac{\text{carry}_t}{12} - D\,(\Delta m_{t+1} - \beta_t\,\Delta g_{t+1})$$

The first term is the carry earned by holding the position; the second is the mark-to-market gain or loss. With $\beta = 1$ the formula reduces to the simple spread, $(m-g)/12 - D\,\Delta(m-g)$.

**Strategies.** Positions are set at month-end with information available at that date and earn the following month's return, net of 1 basis point per unit of turnover.

| Strategy | Construction |
|---|---|
| Simple spread | Long mortgage bonds, short one unit of government duration per unit of mortgage duration. |
| Beta-hedged | Government leg scaled by $\beta_t$, the slope of monthly mortgage-yield changes on government-yield changes over the previous 60 months. The unhedged part is funded at the short rate. |
| Beta-hedged, timed | Size $= 1 + z_t$, bounded between 0 and 2, where $z_t$ is the expanding-window z-score of the hedged carry (minimum 36 months). The position is larger when mortgage bonds are cheap and flat when they are very rich. |

## 3. Results

### 3.1 The simple spread is not rate-neutral

Regressing monthly mortgage-yield changes on 10-year government-yield changes gives a slope of **0.59** (Newey-West t = 18.0). The rolling beta ranges from about 0.25 in the low-rate years 2017–2020 to 0.72 today (Figure 2, bottom panel). When rates rise, mortgage yields rise less and the simple spread narrows; when rates fall, it widens. The simple spread trade is therefore partly a bet on the direction of rates.

![Yields, spread and hedge ratio](figures/spread_overview.png)

*Figure 2. Mortgage, 10-year government and 3-month rates (top); simple spread and beta-hedged carry (middle); 60-month rolling hedge ratio (bottom).*

### 3.2 Negative convexity

Change in the spread regressed on the change in the 10-year yield and on its absolute value, Newey-West t-statistics in parentheses:

| | Simple spread | Beta-hedged spread |
|---|---:|---:|
| Δ 10-year yield | −0.414 (−13.1) | −0.018 (−0.6) |
| \|Δ 10-year yield\| | 0.076 (1.7) | 0.086 (2.0) |

In the simple spread the rate exposure dominates. Once it is hedged, the remaining effect is the one predicted by the prepayment option: large rate moves in either direction widen the hedged spread, significant at the 5% level.

### 3.3 Mean reversion

The beta-hedged carry mean-reverts with an AR(1) half-life of **7.2 months**, against 15.7 months for the simple spread. Regressing its change over the next *h* months on its deviation from the mean gives negative and significant slopes at all horizons (1 month: −0.09, t = −2.1; 12 months: −0.35, t = −2.7; R² = 0.16).

### 3.4 Performance

**Table 1. Performance, net of costs (common sample 1993 to October 2026, unscaled)**

| | Simple spread | Beta-hedged | Beta-hedged, timed |
|---|---:|---:|---:|
| Annual return | 0.98% | 1.86% | 2.35% |
| Annual volatility | 2.86% | 2.17% | 1.94% |
| Sharpe ratio | 0.34 | 0.86 | 1.21 |
| Skewness | 0.07 | −0.70 | 1.13 |
| Maximum drawdown | −7.7% | −8.2% | −8.2% |
| Share of positive months | 54% | 67% | 55% |
| Worst month | −2.8% | −2.9% | −2.4% |
| Correlation with Δ 10-year yield | 0.66 | −0.01 | −0.03 |

Returns are per unit of notional and unlevered; relative-value funds run such positions with leverage. Hedging the rate exposure raises the Sharpe ratio from 0.34 to 0.86 but turns the return distribution negatively skewed: the hedged trade earns a steady carry and loses in concentrated episodes, the typical profile of a risk premium. Timing the position by the level of the carry adds return, lowers volatility and restores positive skewness. The timed strategy wins in fewer months than the static hedged version, because it is small when the carry is low and large after the spread has widened.

### 3.5 Stress episodes

**Table 2. Cumulative return over each episode (%), with changes in the 10-year yield and the simple spread (basis points)**

| Episode | Simple | Hedged | Hedged, timed | Δ 10y yield | Δ spread |
|---|---:|---:|---:|---:|---:|
| ERM crisis (Sep 1992 – Aug 1993) | −5.30 | −1.44 | 0.09 | −317 | 205 |
| 1994 bond market rout | 9.60 | 3.76 | 7.60 | 265 | −163 |
| Russia / LTCM (Aug – Oct 1998) | −1.07 | −0.49 | −0.66 | −22 | 30 |
| Global financial crisis | 1.33 | 3.26 | 3.17 | −100 | −13 |
| Euro debt crisis | −2.03 | 1.62 | 1.41 | −154 | 49 |
| Krone peg defence (2015) | −0.79 | 0.38 | 0.40 | −41 | 21 |
| COVID-19 shock | −0.08 | −0.41 | −0.14 | 10 | 6 |
| 2022 rate shock | −0.07 | −6.40 | −7.42 | 269 | 15 |

Two episodes illustrate the hidden rate exposure of the simple spread. During the ERM crisis yields fell by 317 bp and the simple spread widened by 205 bp; in 1994 yields rose by 265 bp and the simple spread narrowed by 163 bp. Most of the simple trade's loss in the first case and gain in the second come from the rate move, not from the mortgage premium; the hedged strategy is much less affected.

2022 is the main risk of the hedged trade. Yields rose by 269 bp in a few months. As rates rose, prepayments stopped and mortgage bonds extended in duration, so mortgage yields rose much more than the hedge ratio assumed. The rolling beta, estimated on the low-rate years when it was around 0.3, climbed to 0.7 only as the move unfolded (Figure 2). The position was under-hedged exactly when convexity mattered most, and the hedged strategies lost 6–7%. This is negative convexity in practice, and the reason relative-value investors hedge callable bonds with option-adjusted, rate-dependent durations rather than historical betas.

### 3.6 Robustness

**Table 3. Sharpe ratios under alternative assumptions**

| | Simple spread | Beta-hedged | Beta-hedged, timed |
|---|---:|---:|---:|
| Spread duration 3 years | 0.52 | 1.23 | 1.49 |
| Spread duration 5 years (baseline) | 0.34 | 0.86 | 1.21 |
| Spread duration 7 years | 0.26 | 0.70 | 1.07 |
| Beta window 36 months | 0.34 | 0.83 | 1.21 |
| Beta window 120 months | 0.34 | 0.77 | 0.97 |

The ranking of the three strategies holds in every specification. On the cleaner but shorter series of 30-year callable mortgage bonds (1987–2012), the beta is 0.71 (t = 18.3), the hedge again removes the rate exposure (correlation 0.02), and Sharpe ratios are 0.36, 0.66 and 0.80. The convexity coefficient has the same sign there but is not significant (t = 0.7).

### 3.7 Current signal (October 2026)

| | |
|---|---:|
| Mortgage bond yield | 3.51% |
| 10-year government yield | 3.12% |
| Simple spread | 39 bp (sample mean 83 bp) |
| Hedge ratio | 0.72 |
| Beta-hedged carry | 68 bp (sample mean 124 bp) |
| Z-score | −0.96 |
| Timed position | 0.04 (essentially flat) |

Mortgage bonds are expensive relative to their history, and the timed strategy holds almost no position.

## 4. Limitations

- **Yield spread, not option-adjusted spread.** Part of the yield pick-up pays for the prepayment option the investor has sold. Practitioners trade the option-adjusted spread (OAS), which requires a prepayment model and is not freely available. The rolling beta captures the average rate sensitivity of mortgage bonds, not its dependence on the level of rates, which is why it lagged in 2022.
- **Index yields.** The Statbank series average across bonds and are not a single tradable security. The spread duration of 5 years is an assumption; Table 3 reports 3 and 7 years.
- **Funding.** Repo rates are proxied by money-market rates spliced from several Statbank series. Before 1992 the splice relies on series with sparse or placeholder values; these years only enter the beta and z-score estimation windows, not the backtest. Mortgage bonds also carry a haircut and a small funding premium that is not modelled.
- **No leverage or capacity constraints.** Returns are per unit of notional.

## 5. Repository structure

```
danish-mortgage-spread/
├── README.md
├── requirements.txt
├── src/
│   └── mortgage_spread.py          # data download, strategies and statistics
├── notebooks/
│   └── danish_mortgage_spread.ipynb # full analysis with outputs
└── figures/
    ├── cumulative_drawdown.png
    └── spread_overview.png
```

## 6. How to run

Open the notebook in Google Colab with the badge above and select **Runtime → Run all**. No API key is required. Locally:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/danish_mortgage_spread.ipynb
```

## References

- Duarte, J., Longstaff, F. A. and Yu, F. (2007). Risk and return in fixed-income arbitrage: Nickels in front of a steamroller? *Review of Financial Studies*, 20(3), 769–811.
- Gabaix, X., Krishnamurthy, A. and Vigneron, O. (2007). Limits of arbitrage: Theory and evidence from the mortgage-backed securities market. *Journal of Finance*, 62(2), 557–595.
- Boudoukh, J., Whitelaw, R. F., Richardson, M. and Stanton, R. (1997). Pricing mortgage-backed securities in a multifactor interest rate environment: A multivariate density estimation approach. *Review of Financial Studies*, 10(2), 405–446.
