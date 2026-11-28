# Security model

[← Back to README](../README.md)

No software is impossible to hack. Version 2.0 was a full review of every surface (desktop app, website, payments,
licence panel, support view, Telegram, installer), with every real issue fixed, a way to rotate every key, and
automated checks on every change.

## Assets and protections

| Asset | Where it lives | Protection |
|---|---|---|
| Trader's MT5 account and orders | Trader's PC/VPS | Dashboard login (PBKDF2-SHA256, optional TOTP), per-connector keys, two-key execution switch, pre-trade checks, kill switch and `STOP` file |
| MT5 password | Never handled | Connector attaches to an already logged-in terminal |
| Telegram bot token | Trader's PC | Masked after saving, never sent to the provider, redacted from support logs |
| Licences and payments | Licence server | Ed25519-signed licence statements with a rotating key ring, HMAC-verified payment webhooks with currency and order matching |
| Customer contact details | Licence server | Admin login with TOTP, lockout, HTTPS, no public listing |
| Support snapshot (opt-in) | Licence server | Licence key + machine id must match, read-only view, deleted on opt-out or after 30 days |

## Hardening in v2.0 (selected)

| Area | Change |
|---|---|
| Rate limiting | Client IP only taken from `X-Forwarded-For` when explicitly behind a trusted proxy, so attempt limits can't be bypassed by spoofing the header. |
| Licence integrity | Release builds embed the trusted public keys in code and ignore key files and environment variables; licence server must be HTTPS. |
| Licence transfer | Moving a licence to a new PC needs the purchase email as well as the key, with a per-key attempt limit. |
| Admin panel | Optional TOTP, per-email and per-IP lockout, 12-hour sessions, global logout on password or 2FA change, CSRF-protected logout, 12+ character passwords. |
| DNS rebinding | The local dashboard only answers to `localhost` / IP Host headers, so a web page can't reach it through its own domain. |
| Template injection | JSON embedded in pages is escaped so a value containing `</script>` can't execute. |
| Telegram actions | Confirm and move-stop buttons only work in the owner's private chat; callback data is signed and single-use. |
| Sessions | Changing the dashboard password logs out every other device. |
| Payments | Long random order ids, partial key display on the receipt page, currency check on webhooks, real payments refused over plain HTTP. |
| Request limits | Bodies over 64 KB refused (3 MB for support snapshots); bounded rate-limit tables. |
| Supply chain | Exact dependency pins, pip-audit and govulncheck in CI, Dependabot. |

Already in place before 2.0: CSRF tokens on every form, strict security headers (CSP, frame-ancestors none,
nosniff, no-store on private pages, HSTS behind HTTPS), journal uploads validated by content with random names and
no path traversal, installer refuses zip entries outside its folder, cross-tenant access tests on every route.

## Key rotation

Every secret has a documented rotation path: licence signing keys (new key id, old apps keep working until the key
is retired), admin password and TOTP seed, website session key, payment API keys and webhook secret, code-signing
certificate, and on the trader side the Telegram token, dashboard password, connector keys and app session key.

## CI security gates

`pytest` (including security regressions) · `pip-audit` · `govulncheck` · Bandit (medium/high fail the build) ·
CodeQL for Python, JavaScript and Go · gitleaks secret scanning · Dependabot · release builds produce a SHA-256
checksum and a draft release that needs human approval.

## Known limits (honest list)

- A desktop Python app can be modified by a determined person; signing raises the bar but does not make licence
  checks unbreakable. The durable value is server-side: updates, learning and support.
- Whoever controls the trader's PC controls the app and the MT5 terminal. OS hygiene matters.
- LAN phone access is HTTP on the local network (TOTP required); use only on trusted Wi-Fi.
- Until a code-signing certificate is in place, users should verify the published SHA-256 checksum.

Found a problem? Please report it privately to the maintainer rather than in a public issue.
