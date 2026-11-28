# Risk engine and execution

[← Back to README](../README.md)

## Risk rules

| Rule | Evaluation |
|---|---|
| Daily loss limit | Closed P/L today + floating P/L, money or % of the **balance at the trader's local midnight**. Hit → close all, lock until midnight. |
| Daily profit target | Optional lock once reached. |
| Max open positions / trades per day | Extra positions closed newest first. |
| Max lots per trade / total | Size limits. |
| Stop loss required | After a grace period (default 60 s). |
| Minimum reward:risk | TP distance ÷ SL distance; a stop at or past break-even counts as zero risk. |
| Allowed symbols | Exact broker names (suffixes like `.m` supported). |
| No-trade hours | Weekday windows, may cross midnight; optional close-all at window start. |
| Revenge-trade window | New trade within N minutes of a loss is flagged. |
| Prop-firm mode | See below. |

Modes: **Alert** (warn only) and **Enforce** (close offending positions). The server evaluates on each sync,
records each new violation once, notifies Telegram and returns close actions. The connector caches the rules and
keeps enforcing if the server is unreachable; after a restart it rebuilds today's P/L from MT5 deal history.

### Prop-firm challenge mode (v1.9)
- Daily loss on **live equity**, measured from the higher of the day's starting balance and equity, as a % of the
  initial account size.
- Max drawdown **static** (initial − X%) or **trailing** (follows the high-water mark, stops at the initial size).
- Warning at 80% of either limit, lock at 100%, optional close-all in Enforce mode.
- Profit target and minimum trading days tracked; optional lock once passed.
- Generic presets only; the trader copies their firm's exact numbers.

## Pre-trade checks

Every order from every source (ticket, alert, Telegram, copier, automation) passes all of these on the server, and
the broker-dependent ones again on the connector:

```
kill switch off            execution enabled (dashboard)   execution = on (connector.ini)
not locked by daily limit  outside no-trade hours          symbol allowed
broker trade mode allows   lots within min/max/step        stops valid vs stops/freeze level
max lots / open / per day  stop loss present               reward:risk ≥ minimum
risk ≤ hard cap (2%)       worst case can't breach daily limit
free margin buffer (20%)   alert ≤ 2 candles old           price moved ≤ 0.35R from alert entry
```

```python
# illustrative
def check(order, ctx) -> list[str]:
    reasons = []
    for rule in CHECKS:              # each returns None or a plain-English reason
        if (why := rule(order, ctx)):
            reasons.append(why)
    return reasons                   # empty list = allowed; otherwise shown to the trader verbatim
```

## Position sizing

`lots = (balance × risk%) / (stop distance in ticks × tick value)`, rounded **down** to the broker's lot step,
clamped to min/max. For CFDs such as gold, the money-per-lot at the stop comes from MT5's own profit calculation
instead of the published tick value, after a broker was found to report a tick value that produced lots about 9×
too large.

## Trade management

For positions opened through the assistant (optionally manual ones): move stop to break-even + lock at +1R,
trailing stop from a chosen R by a chosen distance, partial close at a chosen R. **Stops only ever tighten.**
Telegram "open-trade tips" suggest break-even at +1R and ATR-based trailing from +1.5R, with a one-tap
"Move SL" button that can also only tighten.

## Trade copier

- Master → many followers, or "all my other accounts"; only within one trader's own accounts.
- Sizing: multiplier, fixed lots, balance ratio, or risk % at the master's stop; per-copy lot cap.
- Symbol mapping (`XAUUSD → GOLD`) or suffix (`.m`).
- Opens, SL/TP changes and closes follow the master; copies of copies are never made.
- Each copy passes the follower's own risk rules and pre-trade checks; skips and broker refusals are reported.

## Kill switch

Three levels: block new orders · block and close assistant positions · block and close **everything** on all
accounts. Releasing requires typing `RELEASE`. On the trading PC an empty `STOP` file next to the connector blocks
all new orders even if the server is compromised or unreachable.

## Automated execution

Off by default. Requires the typed phrase `I ACCEPT AUTOMATED TRADING RISK` (timestamped), an explicit strategy
allow-list, limits (min confidence 55%, 3 trades/day, 2 open, 0.5% risk), and is **demo-only** unless `LIVE` is typed
as a second confirmation. All checks and the kill switch still apply.

## Broker reality layer

Per symbol: volume min/step/max, tick size and value, stops level, freeze level, allowed filling modes, trade mode
(full / long only / short only / close only / disabled), execution mode, spread, swaps, currencies. Requotes and
"server busy" are retried; every other MT5 return code is translated into plain English (e.g. 10019 → "Not enough
money"). The broker's UTC offset is inferred from live quotes, and the source of the offset is shown.
