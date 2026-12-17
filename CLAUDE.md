# CLAUDE.md — sc-api

> Context for AI assistants. Humans: see [README.md](README.md).
> Cross-repo context: read `../TR-GBM-Project/` docs first — `sc-api` is the
> third library in the same family as `tr-api` and `gbm-mx-api` and inherits
> all of its conventions.

## What this is

`sc-api` is the **canonical Python library** for talking to Scalable Capital's
backend (GraphQL + WebSocket). Two downstream projects depend on it:

- `Scalable-Capital-Dashboard` — local single-user dashboard
- `Scalable-Capital-owncloud` — multi-user ownCloud port

**This repo is upstream.** Any change that touches the Scalable protocol
(endpoints, GraphQL operations, auth flow, WS topics) lands here first, then
downstreams adopt it. Workflow rule #1 from
[../TR-GBM-Project/WORKFLOW.md](../TR-GBM-Project/WORKFLOW.md).

## Position in the family

Third trio alongside [[project-tr-trio]] (Trade Republic) and the GBM trio.
Cross-repo docs in [`../TR-GBM-Project/`](../TR-GBM-Project/) are the
source of truth for ALL three trios — architecture, workflow, design system,
ownCloud patches, technical patterns. Don't reinvent — copy and adapt.

```
gbm-mx-api          tr-api          sc-api  ← this repo
   ↓                   ↓                ↓
gbm-dashboard   TR-Dashboard    SC-Dashboard
   ↓                   ↓                ↓
gbm-owncloud    TR-owncloud     SC-owncloud
```

## Why we're not using existing Scalable projects

- **ffischbach/unofficial-scalable-capital-api** (TypeScript) requires a
  HEADED Chromium for login. We solved that cleanly in `tr-api` (Playwright
  headless for the WAF challenge, pure HTTP for the actual login) and apply
  the same pattern here.
- **ScalableCapital/scalable-cli** (Rust, official, 2026-04) covers **only
  Broker**, requires manual email allowlist to `cli.beta@scalable.capital`,
  and uses DPoP token binding with hardware HSMs. Not worth porting to
  Python for €5500+€3000 at stake.

We build our own: pure Python, both auth modes side-by-side (mirroring
`tr-api`), and one library covering Broker + Wealth in one session because
Scalable's GraphQL backend serves both products under the same login.

## Two-mode auth (mirrors tr-api)

1. **Cookie-import** (`sc_api.cookies.import_from_chrome`) — read the
   `de.scalable.capital` session cookies from a real Chrome on the user's
   machine via `pycookiecheat`. No Playwright. Used on workstations.
2. **Programmatic login** (`sc_api.auth.initiate_login` /
   `complete_login`) — email+password, 2FA push approved on the user's
   linked phone. Used on headless servers (ownCloud, CI).

If Scalable uses a bot-protection challenge (Cloudflare / AWS-WAF / similar),
the JS challenge runs through Playwright **headless**, mirroring
`tr_api.waf` — we never open a Chromium window the user sees.

## Auth model — fits the cross-trio table (confirmed 2026-06-16)

|                    | sc-api / Scalable                                |
|--------------------|--------------------------------------------------|
| Initial login      | Auth0 email + password + **push** approval (no TOTP) |
| Access lifetime    | session cookie, ceiling ~8h                       |
| Refresh model      | re-auth on 401/403 (→ `exit 10`); **no** GBM-style proactive Bearer refresh |
| Long-lived secret  | session cookie `{"user":{"userId":personId}}`    |
| Re-MFA cadence     | when the ~8h cookie dies → new push                |
| Endpoint           | `de.scalable.capital` + `/cockpit/graphql` + WS    |

> **CONTRAST with GBM**: SC does **not** suffer from GBM's access-token burn-down.
> Do not apply gbm-mx-api's proactive refresh fix here. The "Update failed"
> we saw was a **config/route** problem (`readRoutes()` not exposing `benchmark`, or
> the wrong account), not a session problem. See ADR `2026-06-16 — SC` in
> [../Portfolio-Master/DECISIONS.md](../Portfolio-Master/DECISIONS.md).

## Data availability (confirmed 2026-06-16)

ONE single Auth0 login, **TWO products** in parallel arrays: **Broker** and
**Wealth** (roboadvisor). **Neither is "solo posiciones" (positions only)** — unlike
GBM's Trading USA account, there is no account with that gap here:

- **Broker**: `inventory.json` (+`fifoPrice`), `cash.json`, `transactions.json`
  (BUY/SELL/DEPOSIT/WITHDRAWAL/DISTRIBUTION/TAX/INTEREST…, discriminator
  `__typename`). `SECURITY_TRANSACTION` carries `side` + `amount` → **no
  order-total gap**.
- **Wealth**: `wealth.json` + `wealth_detail.json` (TWR, `valuationHistory`,
  allocation — rich data).
- Optional: `broker_overview`, `savings`, `watchlist`, `crypto`, `interest`.
- Currency **EUR**.
- Minor gaps: yield-on-cost cross-references `fifoPrice`; `wealth_detail` is fetched once
  (it can lag behind); cursor pagination of `savings` unconfirmed; realtime
  quotes over WS not wired.

→ The "solo posiciones" UI note is **exclusive to GBM**; SC does not carry it.

## Protocol — what we know going in (verify in Phase 0)

- GraphQL endpoint at `de.scalable.capital` backend. Both Broker and Wealth
  positions show up in the same `portfolio` / `inventory` queries.
- WebSocket for live data: valuation stream, quotes per ISIN.
- 2FA: push notification on linked smartphone (mandatory since March 2024,
  no SMS or TOTP option for ongoing logins).
- Native CSV transaction export exists — ground-truth for validation.
- See `docs/protocol.md` (filled from HAR capture + reading
  ffischbach's `src/scalable/client.ts`).

## Subprocess exit codes (canonical — from
[`../TR-GBM-Project/TECHNICAL-PATTERNS.md#2`](../TR-GBM-Project/TECHNICAL-PATTERNS.md))

When the ownCloud port invokes a `sc_api` wrapper, use the **exact** same
exit codes as tr-api and gbm-mx-api. PHP and Python sides BOTH define
them; a smoke test asserts they stay in sync.

| Code | Name              | Meaning                                          |
|-----:|-------------------|--------------------------------------------------|
| 0    | EXIT_OK           | Success; data written                            |
| 10   | EXIT_MFA_REQUIRED | Session expired, user must approve push          |
| 11   | EXIT_MFA_INVALID  | Push rejected / timed out                        |
| 12   | EXIT_AUTH_FAILED  | Email/password rejected                          |
| 20   | EXIT_API_ERROR    | Upstream Scalable returned 5xx / unexpected      |
| 21   | EXIT_TIMEOUT      | Wrapper hung past PHP timeout                    |
| 30   | EXIT_CONFIG_ERROR | Misconfigured (lib missing, paths wrong)         |

Note: Scalable uses push approval, not TOTP — `EXIT_MFA_REQUIRED` /
`_INVALID` map to push state in our wrapper.

## Session refresh strategy

Pattern #5 from
[`../TR-GBM-Project/TECHNICAL-PATTERNS.md`](../TR-GBM-Project/TECHNICAL-PATTERNS.md):
`login_or_refresh()` that tries persisted session → full login (push
required). Persist atomically (tmp → fsync → rename) to
`~/.sc-api/session.json` mode 0600. **Confirmed 2026-06-16**: the session is a
cookie with a ceiling of ~8h; the pattern is **on-demand re-auth on 401/403** (no
keepalive like tr-api, no proactive refresh-Bearer like gbm-mx-api). Poll
`validate2faOnLogin` for ~120s during the push login.

## Repo layout (mirrors tr-api)

```
src/sc_api/
├── __init__.py        ← public re-exports
├── auth.py            ← initiate_login / complete_login (programmatic mode)
├── cli.py             ← `sc-api ...` command
├── client.py          ← ScalableClient (authenticated GraphQL)
├── cookies.py         ← import_from_chrome / save / load / validate
├── documents.py       ← bulk PDF download (confirm Scalable exposes this)
├── exceptions.py      ← hierarchy: ScApiError → AuthError / ApiError / ...
├── portfolio.py       ← inventory (Broker + Wealth combined in one call)
├── profiles.py        ← multi-account profile management
├── protocol.py        ← ScalableWebSocket (async, low-level)
├── savings.py         ← Tagesgeld
├── transactions.py    ← paginated transaction history
├── waf.py             ← bot-challenge token via headless Playwright (if needed)
└── watchlist.py       ← watchlist securities
docs/
├── auth-modes.md          ← cookie-import vs programmatic-login
├── cli-contract.md        ← CLI surface (mirrors tr-api/docs/cli-contract.md)
├── events.md              ← Scalable transaction-type vocabulary
├── protocol.md            ← endpoints + payload shapes (Phase 0)
└── troubleshooting.md
```

## Workflow rules (from TR-GBM-Project/WORKFLOW.md, applied here)

1. **Upstream first.** Library → Dashboard → ownCloud. Bump version +
   CHANGELOG on every protocol change.
2. **Don't break the public surface.** `sc_api.transactions`,
   `sc_api.portfolio`, `sc_api.auth` are used by downstreams. Function-
   signature changes go through add-new + deprecate-old, never rename.
3. **Verify against CSV export.** Scalable's native CSV is ground truth.
   When `sc_api.transactions.fetch_all` returns N items, the CSV must agree.
4. **Tests**: validate manually by running the downstream Dashboard against
   this library and diffing the result against the CSV export.
5. **Privacy hard rules** (same as TR/GBM): `.env`, `credentials`,
   `cookies.txt`, `session.json` always gitignored. `experiments/` and
   `discovery/` gitignored. Tokens redacted in logs. Public docs use
   synthetic ISINs/amounts.

## Language

- Conversations with Carlos: **Spanish**
- Code, identifiers, docstrings, commits: **English**
- UI strings on Dashboard: **English** (matches TR — Scalable's audience is
  German/EU English-speaking, not Spanish like GBM)

## Python version and server

- `requires-python = ">=3.10"`, same floor as tr-api and gbm-mx-api.
- The live server is `snoopy6` (`cloud.damken.com:2222`): Ubuntu 26.04 with
  Python 3.14.4 as the system interpreter (checked 15.12.2026). Code must run on 3.14.
- Each ownCloud app carries its own Python stack. For this trio the venv is
  `/var/www/owncloud/apps/scalable_capital/python/.venv`. The ownCloud deploy script
  (`Scalable-Capital-owncloud/scripts/deploy.sh`) creates it and reinstalls sc-api
  with `--force-reinstall --no-deps`.
- The old setup no longer exists on the live server: `/opt/python-3.11/` and
  `/opt/sc-venv/` were on `snoopy5` (Ubuntu 20.04, Python 3.8), which was frozen on
  13.11.2026. Do not deploy there.
- All modules use `from __future__ import annotations`, and the code avoids PEP 695
  generics, `tomllib`, `@override`, `asyncio.Runner` and `TypeVarTuple`, so it also
  runs on 3.10 and 3.11.

## Current status (2026-06-06)

- Phase 0 (Discovery) — **done via open-source mining**, not via HAR.
  Combined ffischbach (TS, last commit 2026-06-01) + ScalableCapital/
  scalable-cli (Rust, official) into `docs/protocol.md`. 19 GraphQL
  operations + WS topics extracted verbatim.
- Phase 1 (Skeleton) — **done**. 14 Python modules, runnable CLI,
  installs editable cleanly on 3.11. ~3200 LOC.
- Phase 2 (Core endpoints) — **done in scaffold form**. Every operation
  documented in protocol.md has a Python wrapper. Verification against
  Carlos's real account is the only thing pending.
