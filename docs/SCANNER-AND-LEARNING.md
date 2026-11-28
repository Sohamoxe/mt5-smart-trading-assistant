# Scanner and learning engine

[← Back to README](../README.md)

## Pipeline

```mermaid
flowchart LR
  BAR["New closed candle"] --> CTX["Context<br/>indicators · regime · volatility pct<br/>session · HTF trend · S/R levels"]
  CTX --> STRAT["22 strategies<br/>(closed data only)"]
  STRAT --> BUILD["Build alert<br/>stop 0.5–3.5 ATR · target nR · entry = close"]
  BUILD --> FILT{"Filters"}
  FILT -->|"muted · low confidence · news window<br/>wrong mood · against HTF · costs > 15% risk<br/>duplicate of a better alert · hourly cap"| SHADOW["Shadow list<br/>(reason recorded)"]
  FILT -->|passes| SENT["Sent: dashboard + Telegram"]
  SENT --> TRACK["Outcome tracker"]
  SHADOW --> TRACK
  TRACK --> REC["Learning record<br/>result in R + all features"]
  REC --> MODEL["Learning engine"]
  MODEL --> FILT
```

## Strategy library

| Family | Strategies |
|---|---|
| Trend following | EMA 9/21 cross with 200 EMA filter · Supertrend flip · Ichimoku Tenkan/Kijun cross outside the cloud · Pullback to 20 EMA (ADX > 25, stacked EMAs) |
| Momentum | MACD signal cross on the far side of zero · Stochastic turn in a 50/200 EMA trend |
| Reversal | RSI back through 30/70 · RSI divergence |
| Breakout | Donchian 20-bar · Bollinger-inside-Keltner squeeze · Asian range breakout at London open · Inside-bar breakout |
| Support/resistance | Bounce off a level touched twice (swing-point clusters) · Break and retest |
| Smart-money concepts | Order block retest · Fair value gap fill · Change of character · Liquidity sweep |
| Candle patterns | Engulfing after a pullback · Pin bar at a 10-bar extreme · Morning/evening star |
| Mean reversion | Bollinger re-entry in a range, targeting the middle band |

All indicators (EMA, SMA, RSI, ATR, MACD, Bollinger, Keltner, Stochastic, ADX, Supertrend, Donchian, Ichimoku, swing
points) are implemented in plain Python with **no look-ahead**: a swing point is only used once it is confirmed.

## Alert quality (v1.7)

Each candidate gets a 0–100 quality score and an A/B/C grade from: past results in context, higher-timeframe
agreement (M5/M15 vs H1, H1 vs H4), confluence with other strategies, **market mood** (trending / ranging /
volatile, with a family-to-mood suitability table that is overridden once the strategy has its own record in that
mood), cost-to-risk ratio and upcoming high-impact news. When several strategies fire the same direction on the same
symbol, only the best is sent, with "Also agree: …".

## Outcome tracking

- Checked on the smallest stored timeframe.
- Target first → win (+nR); stop first → loss (−1R).
- Gap through a level → filled at that candle's open.
- **Both touched in one candle → loss** (pessimistic by design).
- Expiry (default 48 candles) → scored at that close.
- Max favourable / adverse excursion recorded.

## Learning engine

### 1. Weighted evidence
Each record has a weight: `0.5 ** (age_days / half_life)` (default half-life 120 days), times 0.3 if it came from a
backtest. Effective sample size uses Kish's formula **capped at the summed weight**:

```python
# illustrative
def evidence(cell):
    kish = cell.sum_w ** 2 / cell.sum_w2
    return min(kish, cell.sum_w)   # 500 backtest rows at 0.3 count as 150, not 500
```

Without the cap, a uniform weight is invisible to Kish's formula and 500 backtest trades would be treated as 500
independent live trades, which was the root cause of over-muting fixed in v1.5.

### 2. Hierarchical win probability
Layers `all → strategy → strategy×symbol → strategy×symbol×timeframe`, each estimated as
`(wins + k·p_parent) / (n + k)`. Context terms (session, regime, volatility, HTF, confluence, direction, mood,
broker) then shift the log-odds by how much each has mattered *for that strategy*. The alert page lists the terms
that moved the score most.

### 3. Logistic regression, only when it wins
Features include strategy × condition interactions plus RSI, ADX, ATR percentile and distance from the 200 EMA.
Trained with weighted SGD in plain Python. Evaluated on the most recent 20% of records it did not see, by log-loss
and AUC; used (averaged with the Bayesian estimate) **only if it beats it**.

### 4. Calibration and honesty checks
- Platt scaling fitted on held-out predictions, kept only if Brier score improves.
- Walk-forward evaluation: Brier score and skill vs base rate, scored only on unseen data.
- Drift detection: last 30 results vs history, z-test; flagged on alerts, the Learning tab and Telegram.
- Sent vs shadow running total: if filtering works, the sent line ends above the shadow line.

### 5. Muting, probation and playbooks (v1.5)

```mermaid
stateDiagram-v2
  [*] --> Active
  Active --> Muted: evidence ≥ N and mean ≤ −0.10R and P(edge>0) < 15%
  Muted --> Probation: after 7 days
  Probation --> Active: next 15 tracked (shadow + live) alerts net positive
  Probation --> Muted: not positive, clock restarts
  Muted --> Muted: playbook exception still alerts in proven conditions
```

`P(edge > 0)` uses a normal approximation of the weighted mean R and its standard error. Per-chart muting
(strategy × symbol × timeframe) needs twice the evidence, because with hundreds of charts some look bad by chance.
The trader's "Always on" / "Mute" override wins over everything.

## Backtester

- Same strategy code and outcome rules as live.
- **Costs**: buys fill at ask, sells are stopped by the ask, slippage on market fills, commission per lot converted via
  the broker's tick value. Source priority: user setting → broker's live spread → typical-cost table.
- **Out-of-sample**: last 30% by time, with verdicts *held up / faded / improved recently / negative in both*.
- **Walk-forward** folds to separate a steady edge from one lucky period.
- Report: hit rate, average and total R, profit factor, max drawdown in R, **t-statistic**, breakdowns by strategy,
  symbol, timeframe, regime, HTF and session, plus an explicit list of assumptions.
- Optional: seed the learning engine with the results (at backtest weight).

A validation page re-derives recent alerts from stored candles to check entry, stop/target sides, outcome
reproducibility and missing candles.
