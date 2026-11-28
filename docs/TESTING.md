# Testing and CI

[← Back to README](../README.md)

**156 automated tests, 22 suites, ~35 s on a laptop.** `core/` is dependency-free and deterministic, so most logic
is tested directly; server tests run the real FastAPI app against a temporary SQLite database.

| Suite | Tests | What it covers |
|---|---:|---|
| Scanner core | 17 | Indicators without look-ahead, strategy triggers, alert building, outcome rules (gap, both-touched = loss, expiry), lot sizing |
| Risk engine | 12 | Every rule type, Alert vs Enforce, no-trade windows across midnight, reward:risk edge cases |
| Reliability | 12 | Costs vs hand calculation, sells stopped by the ask, OOS and walk-forward, Platt calibration, drift, volume/price/filling rules, deposits not moving the limit, local-midnight reset, offline enforcement after restart |
| Security and plans (v2.0) | 12 + 7 | Forwarded-IP spoofing, admin TOTP and session expiry, CSRF logout, key rotation and retirement, webhook currency, masked keys, oversize requests, plan gating and offers; DNS rebinding, script-safe JSON, Telegram group taps refused, built-in keys win, HTTPS-only licence server, session revocation |
| v1.7 alerts | 11 | HTF check, news window, market mood, quality grade, one alert per trade, trade tips |
| Licence server | 10 | Signed trials, tampered tokens rejected, trial-to-paid conversion, idempotent renewals, PC moves, payment signatures, manual and UPI payments needing approval |
| Server | 9 | Full flow with privacy checks, enforcement close actions, dashboard close commands, connector token binding, blocked licences, account limits, CSRF and single-use licences, admin sees no trade data |
| Execution core | 9 | Pre-trade checks, sizing, management (BE, trailing, partial), copier diff |
| v1.8 UI | 8 | TOTP against the RFC test vector, drawdown and strategy analytics, charts API privacy, two-step login from another device, phone access gating |
| MT5 source | 7 | Fake `MetaTrader5` module: trade building, candles and specs, requote retry with slippage, stops-too-close and disabled symbols, plain-English broker errors, modify and partial close, reconnects |
| Telegram buttons | 7 | Signed callbacks, single decision per alert, Confirm → queued order, refusals |
| Scanner server | 6 | Feed negotiation, bar validation, live scanning to learning with privacy, backtest seeding, settings and overrides, quiet hours and symbol mapping |
| Execution server | 5 | Manual order round trip with management and kill switch, connector refusal and STOP file, one-click and opt-in auto, copier between own accounts, results can't touch another account's orders |
| v1.9 features | 5 | Prop-firm maths, journal uploads, reports, multi-follower copier |
| Analytics | 4 | Deal folding, expectancy, drawdown, repeated-mistake detection |
| Security (cross-tenant) | 4 | Every route with an id is private, connector keys and web sessions are separate, security headers, additive DB migration |
| Live prices, support share, close alerts, desktop setup, connector | 3 · 3 · 2 · 2 · 1 | Pulse endpoint, snapshot redaction and deletion, closed-trade notifications, installer setup flow, connector loop |

## Simulators

- **Trader simulator**: generates months of realistic trade history (wins, losses, revenge trades, missing stops)
  for analytics and demo accounts.
- **Market simulator**: regime-switching candle generator so the scanner, outcome tracker, learning and backtester
  can be exercised end to end without a broker. Anything produced from simulated data is labelled in the UI.

## Field testing

On a real MT5 demo account (MetaQuotes demo server):

- risk-rule warnings (no stop loss, max one open position),
- full trade-history sync and analytics,
- scanner alert → Telegram **Confirm** → order placed → position closed → P/L notification,
- gold lot sizing against the broker's contract specification.

## CI pipeline

```mermaid
flowchart LR
  P["push / PR / weekly"] --> T["pytest"]
  P --> D["pip-audit + govulncheck"]
  P --> B["Bandit"]
  P --> Q["CodeQL<br/>Python · JS · Go"]
  P --> G["gitleaks"]
  TAG["version tag"] --> REL["tests → build installer → sign (if cert) → SHA-256 → provenance → DRAFT release"]
```
