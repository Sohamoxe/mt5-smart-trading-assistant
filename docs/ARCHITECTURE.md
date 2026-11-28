# Architecture and data flows

[← Back to README](../README.md)

## Components

| Component | Runs on | Responsibility |
|---|---|---|
| `core/` | everywhere (pure Python, no deps) | Rules, risk evaluation, analytics, indicators, 22 strategies, scanner, learning, backtester, broker-spec maths, costs, pre-trade checks, trade management, copier sizing, prop-firm maths, news filter, quality scoring, market and trader simulators |
| `connector/` | Windows, one process per MT5 terminal | Reads account, positions, deals, symbol specs and closed candles through the official `MetaTrader5` package; applies close actions; re-checks and sends orders; reconnects with back-off; enforces cached rules offline |
| `server/` | Trader's PC or VPS (`127.0.0.1:8765`) | FastAPI app: connector API, web UI, background worker (learning refresh, outcome tracking, reports, news download, Telegram polling), SQLite/Postgres |
| `desktop/` launcher | Trader's PC | Runs the server hidden, starts with Windows, watches settings files (e.g. LAN phone access), opens the browser |
| `installer/` | Build machine → trader's PC | Go program with an embedded Python runtime and the app as a zip payload; per-user install, in-place upgrade that keeps the data folder, uninstall entry |
| `licence_server/` | Provider cloud | Website, pricing and checkout, payment webhooks, Ed25519 licence signing with a key ring, admin panel, opt-in support view |

Data folder (`%LOCALAPPDATA%\SmartTradingAssistant`) is separate from the program folder, so upgrades never touch
trader data.

## Connector sync loop

```mermaid
sequenceDiagram
  autonumber
  participant MT5 as MT5 terminal
  participant C as Connector
  participant S as Server
  participant T as Telegram

  loop every ~5 s
    C->>MT5: account_info, positions_get, history_deals_get
    C->>S: POST /api/connector/sync {account, positions, new deals, health}
    S->>S: fold deals into trades, evaluate risk rules
    S-->>T: new violations (once each)
    S-->>C: {rules, close actions, scanner watchlist, orders, kill state, exec settings}
    C->>C: cache rules (offline enforcement)
    C->>MT5: close rule-breaking positions
    C->>C: re-check each queued order with live prices
    C->>MT5: order_check → order_send
    C->>S: POST /order-results (re-sent until acknowledged)
  end
  loop every 1 s
    C->>S: POST /pulse {equity, open P/L, bid/ask for watchlist}
  end
  opt feed account, new closed candle
    C->>S: POST /bars [[t, o, h, l, c, v], ...] + symbol specs
    S->>S: run strategies → score → send or shadow
  end
```

Design notes

- The server answers **what the connector should do**; the connector never needs an inbound port.
- The sync response tells the feed connector the last candle time stored per symbol/timeframe, so only newer closed
  candles are uploaded (idempotent and resumable).
- Health (terminal connected, Algo Trading allowed, last error, ping, reconnect count) is reported separately so the
  UI can say *why* orders can't go through.

## Order lifecycle

```mermaid
flowchart TD
  SRC["Order source<br/>ticket · alert one-click · Telegram Confirm · copier · auto rule"] --> PT1{"Server pre-trade checks"}
  PT1 -- refused --> R1["Shown with every reason"]
  PT1 -- passed --> Q["Order queue<br/>MT5 comment tag · expiry: open 90 s, modify 60 s, close 5 min"]
  Q -- next sync --> PT2{"Connector re-check<br/>live price · margin · broker rules · STOP file · execution=on"}
  PT2 -- refused --> R2["Reported back"]
  PT2 -- passed --> M["MT5 order_check → order_send<br/>filling mode fallback IOC → FOK → Return"]
  M --> RES["Result: ticket, fill, slippage, latency, retcode"]
  RES --> ACK{"Acknowledged by server?"}
  ACK -- no --> RES
  ACK -- yes --> DONE["Trading page + Telegram"]
  Q -. "no result after 5 min" .-> UNK["status = unknown, flagged for review"]
```

The `STA#<id>` tag in the MT5 comment makes sends idempotent across restarts and lets positions be matched back to
the order (and strategy) that opened them, which powers "win rate by strategy" analytics.

## Telegram Confirm / Reject

```mermaid
sequenceDiagram
  participant S as Server worker
  participant B as Trader's bot
  participant U as Trader
  S->>B: sendMessage(alert, buttons: signed callback data)
  U->>B: taps ✅ Confirm
  S->>B: getUpdates (long polling)
  S->>S: verify signature · private chat · owner chat id · alert not decided yet
  S->>S: pre-trade checks (stale alert ≤ 2 candles, price moved ≤ 0.35R, rules, kill switch)
  S->>S: enqueue order sized at account's default risk
  S->>B: editMessage (buttons removed) + result
```

Long polling means no webhook and no public URL: it works on a home PC behind NAT.

## Licence activation

```mermaid
sequenceDiagram
  participant A as App
  participant L as Licence server
  A->>L: HTTPS activate {licence key, purchase email, machine id, trusted key ids}
  L->>L: rate limit per IP and per key · check plan, expiry, seats
  L-->>A: licence statement signed with Ed25519 (kid)
  A->>A: verify with public keys embedded in the build
  A->>A: gate features by plan (accounts, symbols, execution, copier, auto)
```

Key rotation: the server holds a key ring; new statements use the newest key, old apps keep verifying with the
key id they trust until that key is retired.

## Opt-in support view

When the trader enables sharing, the app sends a **read-only snapshot** every 5 minutes: balances, open and recent
trades, order results with broker return codes, rule warnings, connection health and recent warning/error log lines
(tokens and passwords are redacted on the trader's PC before sending). The admin view has no actions. Switching off
deletes the server copy immediately; stale copies are deleted after 30 days.
