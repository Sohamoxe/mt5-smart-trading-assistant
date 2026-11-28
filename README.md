<div align="center">

# Smart Trading Assistant for MetaTrader 5

**Risk engine · learning market scanner · Telegram one-tap execution · multi-account analytics**

A self-hosted trading co-pilot for forex and gold traders on MetaTrader 5, built in Python (FastAPI) with a
Windows connector, a statistical learning engine and a signed-licence SaaS backend.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.165-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.1-D71F00)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader_5-Python_API-1E5BAA)
![Go](https://img.shields.io/badge/Installer-Go-00ADD8?logo=go&logoColor=white)
![Tests](https://img.shields.io/badge/tests-156_passing-2EA44F)
![Security](https://img.shields.io/badge/CI-Bandit_·_CodeQL_·_pip--audit_·_gitleaks-6E40C9)
![Status](https://img.shields.io/badge/status-v2.0_beta-F0B429)

<img src="docs/screenshots/overview.jpg" alt="Multi-account overview with equity curve, P/L calendar and repeated-mistake analysis" width="100%">

</div>

> **About this repository.** This is a public technical showcase: architecture, design decisions, algorithms and
> screenshots. The product source code, licence-signing keys and customer data are private and are not published
> here. Small snippets below are illustrative pseudocode. All screenshots use the built-in simulator and demo data.

---

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Feature tour](#feature-tour)
- [Engineering highlights](#engineering-highlights)
- [Testing and CI](#testing-and-ci)
- [Security](#security)
- [Version history](#version-history)
- [Deep-dive docs](#deep-dive-docs)

---

## What it does

Retail traders lose money far more often from **broken discipline** than from bad entries: no stop loss, revenge
trades, oversizing after a loss, trading through news. Smart Trading Assistant sits next to the trader's MT5
terminals and does four jobs:

| Layer | What it does |
|---|---|
| **Risk engine** | Per-account rules (daily loss limit, max open positions, stop loss required, minimum reward:risk, no-trade hours, revenge-trade window, prop-firm challenge limits). *Alert* mode warns, *Enforce* mode closes the offending positions within one sync cycle, and keeps enforcing **offline** from a cached rule set. |
| **Analytics** | Folds raw MT5 deals into whole trades and computes expectancy, profit factor, drawdown, streaks, results by hour/weekday/symbol, plus a **"mistakes that repeat"** report that prices each bad habit in money. |
| **Learning scanner** | 22 rule-based strategies run on every closed candle across symbols and timeframes. Every alert, sent or held back, is tracked to its stop/target, and a Bayesian + logistic model learns which setups work in which context, mutes losers and brings them back on probation. |
| **Execution** | Order ticket, one-click "trade this alert", **Telegram ✅ Confirm / ❌ Reject** buttons, break-even/trailing/partial-close management, a trade copier and a kill switch. Every order goes through the same pre-trade checks twice: on the server and again on the connector with live broker data. |

Around it sits a small SaaS backend: a website with checkout, **Ed25519-signed licences**, plan-based feature
gating, a provider admin panel, and an opt-in read-only support view.

---

## Architecture

```mermaid
flowchart TB
  subgraph PC["Trader's Windows PC or VPS"]
    direction TB
    MT5["MT5 terminals<br/>one per account, already logged in"]
    CONN["Connectors<br/>MetaTrader5 Python API · offline rule cache · order re-check"]
    MT5 <--> CONN
    subgraph APP["Dashboard server · FastAPI on localhost"]
      direction LR
      API["Connector API"]
      RISK["Risk engine"]
      SCAN["Scanner<br/>22 strategies"]
      LEARN["Learning engine<br/>Bayes · logistic · Platt"]
      EXEC["Execution<br/>queue · copier · kill switch"]
      WORKER["Background worker<br/>Telegram · reports · news"]
      LIC["Licence client<br/>plan gating"]
      DB[("SQLite / Postgres")]
      API --> RISK & SCAN & EXEC
      SCAN <--> LEARN
      RISK & SCAN & EXEC & LEARN --> DB
      WORKER --> LEARN
    end
    CONN <-- "sync every 5 s · price pulse every 1 s<br/>closed candles · orders and results" --> API
  end
  TG["Trader's own Telegram bot<br/>alerts · Confirm / Reject · reports"]
  LS["Licence server (cloud)<br/>Ed25519 licences · checkout · admin · support view"]
  WORKER <-- "long polling, no open ports" --> TG
  LIC <-- "HTTPS, signed licence" --> LS
```

**Key decisions**

- **The connector attaches to an MT5 terminal that is already logged in.** The MT5 password is never typed into
  the software and never leaves the PC.
- **Dumb transport, smart server, paranoid connector.** The server decides; the connector re-validates every order
  against live prices, margin and broker rules before calling `order_send`. Either side can refuse.
- **Pull, don't push.** The connector polls the server, and Telegram is read by long polling, so the whole product
  runs on a home PC behind NAT with no open ports.
- **Trader data stays local.** Trades, balances and the Telegram token live on the trader's machine. The licence
  server sees keys, plans and emails only, unless the trader opts in to support sharing.
- **`core/` has zero dependencies.** Risk, analytics, indicators, strategies, scanner, learning, backtester and
  simulators are pure Python, so they are deterministic and fast to unit-test.

More diagrams (sync loop, order lifecycle, Telegram confirm, licence activation): [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## Tech stack

| Area | Choice | Why |
|---|---|---|
| Language | Python 3.12 | The official `MetaTrader5` package is Python; one language across connector, server and math. |
| Web | FastAPI · Starlette · Uvicorn · Jinja2 | Async-friendly API for the connectors plus server-rendered pages. |
| Data | SQLAlchemy 2 · SQLite (Postgres via `DATABASE_URL`) | Zero-setup on a trader's PC, additive auto-migration on start. |
| Front end | Vanilla JS, Canvas candle charts, Chart.js | No build step; live updates every second without page reloads. |
| Math / ML | Hand-written: indicators, Bayesian shrinkage, logistic regression, Platt scaling, walk-forward | No numpy/pandas dependency inside the shipped app; every number is explainable on screen. |
| Messaging | Telegram Bot API (long polling, signed callback data) | Works without a public address; buttons can't be forged or replayed. |
| Crypto | `cryptography` (Ed25519), PBKDF2-SHA256, HMAC, TOTP | Signed licences, password hashing, payment webhooks, two-step login. |
| Installer | Go (single `.exe`, embedded Python runtime + app payload) | Per-user install with no admin rights, upgrade-in-place, clean uninstall. |
| CI/CD | GitHub Actions: pytest, pip-audit, govulncheck, Bandit, CodeQL, gitleaks, Dependabot | Every change is tested and scanned; releases are built, checksummed and drafted for human approval. |

Size: about **14,500 lines of Python**, plus the Go installer and front-end JS; **156 automated tests**.

---

## Feature tour

### Learning market scanner
Alerts carry entry, stop, target, lot size, a quality grade, a calibrated confidence and the reasons behind it.
Weaker setups go to a **shadow list** and are tracked anyway, so the scanner can prove whether its filtering helps.

<img src="docs/screenshots/scanner-alerts.jpg" alt="Scanner alerts grid" width="100%">

<table>
<tr>
<td width="50%"><img src="docs/screenshots/alert-detail.jpg" alt="Alert detail with chart, quality score and reasons"></td>
<td width="50%"><img src="docs/screenshots/scanner-learning.jpg" alt="Learning dashboard: sent vs shadow, calibration, strategy table"></td>
</tr>
<tr>
<td><b>Alert detail.</b> Chart at the signal candle, grade and quality score, "why" and "watch out" points, what moved the confidence, size hint and outcome.</td>
<td><b>What the scanner has learned.</b> Sent vs shadow running total, calibration (predicted vs actual), per-strategy edge probability and mute status, "when does it work" breakdowns.</td>
</tr>
</table>

### Honest backtester
Same rules as live, no look-ahead, spread/slippage/commission applied, out-of-sample split and walk-forward folds,
t-statistics per strategy. Results on simulated data are labelled as such.

<img src="docs/screenshots/backtest.jpg" alt="Backtest report" width="100%">

### Live charts
Canvas candle chart fed by the connector, with the forming candle updating every second and open trades and
alerts drawn on it.

<img src="docs/screenshots/live-charts.jpg" alt="Live candle chart with alert SL/TP lines" width="100%">

### Risk rules and execution

<table>
<tr>
<td width="50%"><img src="docs/screenshots/risk-rules.jpg" alt="Risk rules page"></td>
<td width="50%"><img src="docs/screenshots/execution.jpg" alt="Execution settings and order ticket"></td>
</tr>
<tr>
<td><b>Risk rules.</b> Alert or Enforce, daily limits anchored to the trader's local midnight, prop-firm challenge mode on live equity, position limits, reward:risk, no-trade windows.</td>
<td><b>Execution.</b> Connector health, order ticket with preview, hard risk caps, trade management (break-even, trailing, partial) and opt-in automated execution.</td>
</tr>
</table>

### Phone layout

<p>
<img src="docs/screenshots/mobile-overview.jpg" alt="Mobile overview" width="32%">
&nbsp;
<img src="docs/screenshots/mobile-scanner.jpg" alt="Mobile scanner" width="32%">
</p>

Also included: trade journal with screenshots and emotion/plan tags, daily and weekly Telegram reports,
multi-account trade copier, news filter from the economic calendar, two-step login and LAN phone access.

---

## Engineering highlights

**1. Every alert is a labelled experiment.** Outcomes are measured in R (multiples of risk) so gold and EURUSD
compare fairly. A candle that touches both stop and target is scored as a loss, because candles can't tell which
came first.

**2. Hierarchical Bayesian win-rate with shrinkage.** Probability is estimated in layers
(all → strategy → strategy × symbol → strategy × symbol × timeframe), each pulled toward its parent when it has
little data, then shifted by context (session, regime, volatility, higher-timeframe agreement, confluence).

```python
# illustrative
def shrink(cell, parent_p, k=20):
    # weighted wins + k pseudo-observations at the parent's rate
    return (cell.w_wins + k * parent_p) / (cell.w_total + k)
```

**3. ML only when it earns it.** A plain-Python logistic regression with interaction features is trained on the
trader's own records and is used **only if it beats the statistical model on the most recent 20% it never saw**.
Confidence is then Platt-calibrated, again only if that improves held-out Brier score.

**4. Fair muting with probation.** A strategy is muted only when it loses at least 0.10R per alert *and* the
probability of a positive edge is below 15%, with backtest evidence weighted at 30% of live evidence and results
decaying with a 120-day half-life. After 7 days it is put on probation and returns if its next 15 tracked
(shadow) alerts are positive. "Playbook" exceptions keep it alerting in conditions where it has clearly made money.

**5. Exactly-once orders across an unreliable link.** Orders are queued with expiries, tagged `STA#<id>` in the
MT5 comment, and results are re-sent until acknowledged, so a restart or dropped connection never sends an order
twice. A sent order whose result never arrives becomes `unknown` and is flagged for review.

**6. Two keys for real money.** Execution needs a dashboard switch **and** `execution = on` in the connector's
local config. Automated trading additionally needs a typed opt-in, a strategy allow-list, and is demo-only unless
`LIVE` is typed as a second confirmation.

**7. Broker reality.** Lot min/step/max, tick size/value, stops and freeze levels, filling modes (IOC/FOK/Return),
trade mode and broker UTC offset are read per symbol. Lots are rounded down to the step. Gold lot sizing uses MT5's
own profit calculation because some brokers publish a wrong tick value for XAUUSD.

**8. Daily limits that can't be gamed.** The percent daily loss limit is anchored to the balance at the trader's
local midnight (deposits don't move it), and a connector restarting offline re-reads today's closed deals from MT5.

Details: [docs/SCANNER-AND-LEARNING.md](docs/SCANNER-AND-LEARNING.md) · [docs/RISK-AND-EXECUTION.md](docs/RISK-AND-EXECUTION.md)

---

## Testing and CI

**156 tests** in 22 suites, run on every push. Highlights:

- **Cross-tenant leak tests**: every page and API of one trader is requested while logged in as another.
- **Fake MT5 module**: order send/modify/close, requotes, filling-mode fallback and reconnects are exercised
  without a terminal.
- **Market simulator**: deterministic candles drive the scanner, outcome tracker, learning and backtester end to end.
- **Security regressions**: spoofed `X-Forwarded-For`, DNS rebinding, forged Telegram callbacks, licence key-file
  swapping, payment webhook tampering, oversize requests.

Pipeline: `pytest` · `pip-audit` + `govulncheck` · Bandit · CodeQL (Python, JS, Go) · gitleaks · Dependabot ·
tag-triggered release that builds the installer, writes a SHA-256 checksum and opens a **draft** release.

Field-tested on a live MT5 demo account: rule warnings, history sync, Telegram Confirm → order → close
notification. See [docs/TESTING.md](docs/TESTING.md).

---

## Security

Threat-modelled across the app, website, payments, licence panel, support view, Telegram and installer in v2.0.
Summary: [docs/SECURITY.md](docs/SECURITY.md). Highlights: Ed25519 licence key ring with rotation, keys embedded
in release builds, PBKDF2 passwords, TOTP two-step login with lockout, CSRF on every form, strict CSP, Host-header
allow-list against DNS rebinding, private-chat-only Telegram actions, opt-in and redacted support snapshots.

---

## Version history

| Version | Highlights |
|---|---|
| 1.0 | Risk engine, analytics, multi-account dashboard, Telegram alerts, licence panel |
| 1.1 | Market scanner with 22 strategies, outcome tracking, learning engine, backtester |
| 1.2 | Broker rules, reconnects, trading costs, OOS/walk-forward, calibration; order execution, copier, kill switch |
| 1.3 | Telegram Confirm/Reject → real orders; gold lot-size fix; closed-trade notifications |
| 1.4 | One-click Windows installer (Go), setup wizard, trial, website and checkout |
| 1.5 | Fair strategy muting (probation, playbook, cost filter); 1-second live prices |
| 1.6 | Opt-in read-only support view with log redaction |
| 1.7 | Higher-timeframe check, news filter, market mood, A/B/C quality grade, one alert per trade, open-trade tips |
| 1.8 | Dark UI, live candle charts, equity/drawdown, P/L calendar, two-step login, phone access |
| 1.9 | Prop-firm mode, trade journal, daily/weekly reports, multi-follower copier |
| 2.0 | Security hardening, key rotation, CI/CD pipeline, new plan tiers |

Full notes: [docs/CHANGELOG.md](docs/CHANGELOG.md)

---

## Deep-dive docs

- [Architecture and data flows](docs/ARCHITECTURE.md)
- [Scanner and learning engine](docs/SCANNER-AND-LEARNING.md)
- [Risk engine and execution](docs/RISK-AND-EXECUTION.md)
- [Security model](docs/SECURITY.md)
- [Testing and CI](docs/TESTING.md)
- [Changelog](docs/CHANGELOG.md)

---

<div align="center">

Built by **[Soham](https://github.com/Sohamoxe)**. Interested in a demo or the private code? Open an issue or reach out on GitHub.

<sub>Trading involves risk. This software gives alerts and enforces the trader's own rules; it does not guarantee profits and is not investment advice.
Copyright © 2026. All rights reserved: documentation and screenshots are published for viewing only.</sub>

</div>
