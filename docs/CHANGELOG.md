# Changelog

[← Back to README](../README.md)

## 2.0 · Security hardening and plan tiers
- Full security review across app, website, payments, admin, support view, Telegram and installer (see [SECURITY.md](SECURITY.md)).
- Ed25519 licence key ring with rotation and retirement; trusted keys embedded in release builds; HTTPS-only licence server.
- Admin TOTP, lockout, 12-hour sessions, global logout; licence moves need the purchase email.
- DNS-rebinding Host guard, script-safe JSON, private-chat-only Telegram actions, bot token masking, connector key rotation.
- GitHub Actions: tests, pip-audit, govulncheck, Bandit, CodeQL, gitleaks, Dependabot, draft releases with checksums.
- New plan tiers with feature gating; 7-day trial. Tests: 137 → 156.

## 1.9 · Prop-firm mode, journal, reports, copier
- Prop-firm challenge rules on live equity (daily loss, static/trailing drawdown, target, minimum days).
- Trade journal with notes, emotion, plan adherence, rating, tags, screenshots and per-trade candle chart.
- Daily and weekly Telegram reports with catch-up if the PC was off.
- Copier: one master to many followers, pause/resume all, skip/refusal notifications.

## 1.8 · New UI, live charts, two-step login
- Dark theme with light toggle; responsive phone layout with bottom navigation.
- Canvas candle charts with live forming candle, positions, alerts and closed trades.
- Equity curve with drawdown strip, daily P/L calendar, win rate by strategy/pair/hour.
- TOTP two-step login; LAN phone access (requires two-step, PC-only pages blocked remotely).

## 1.7 · Smarter alerts
- Higher-timeframe check, economic-calendar news filter with offline fallback, market-mood classification.
- Quality score 0–100 and A/B/C grade with "why" and "watch out"; money at risk in account currency (optional INR).
- One alert per trade when several strategies agree (also fixed duplicate auto-trades).
- Open-trade tips: break-even at +1R, ATR trailing from +1.5R, one-tap "Move SL" (tighten only).

## 1.6 · Support view
- Opt-in, read-only support snapshot with on-device log redaction; deleted on opt-out or after 30 days.

## 1.5 · Fair muting and live prices
- Backtest evidence weighted correctly (Kish ESS capped at summed weight), minimum loss threshold, probation, playbook exceptions, cost-to-risk filter. In a 4-symbol × 120-day replay, muted strategies dropped from 17/22 to 6/22.
- 1-second price pulse: live equity, P/L and bid/ask without page reloads.

## 1.4 · Installer and self-serve sales
- One-click Go installer with embedded Python, per-user install, start with Windows, upgrade in place.
- Setup wizard (MT5 auto-detect, Telegram), trial, website, checkout and admin.

## 1.3 · Telegram execution
- ✅ Confirm / ❌ Reject buttons on alerts place or discard the exact trade through full pre-trade checks.
- Gold/CFD lot sizing from MT5's own profit calculation; closed-trade notifications with P/L and close reason.
- First field tests on a real MT5 demo account.

## 1.2 · Reliability and execution
- Broker rules per symbol, filling-mode fallback, reconnects, plain-English return codes, broker UTC offset.
- Daily limit anchored to local midnight, deposit-proof, restart-proof offline.
- Backtest costs, out-of-sample and walk-forward, Platt calibration, drift detection, minimum samples, validation page.
- Order queue with idempotent tags, order ticket, one-click from alerts, trade management, copier, kill switch, opt-in automation.

## 1.1 · Market scanner with learning
- 22 strategies, outcome tracking in R, Bayesian + logistic learning, auto-mute and recovery, backtester, market simulator.

## 1.0 · Control and review
- Risk engine (Alert/Enforce), analytics with repeated-mistake detection, multi-account dashboard, Telegram alerts, licence panel.
