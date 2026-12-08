# Network provider inventory (Phase 0)

Research snapshot for [NETWORK_PLAN.md](NETWORK_PLAN.md) Phase 0, collected
2026-12-08. This is an inventory, not a provider decision: the decision gate
requires concrete consumer use cases, which are not yet recorded. No network
API is specified or implemented by this document.

## Decision gate status: DEFERRED

Phase 0 requires collecting concrete consumer use cases first and deciding
whether these belong in picoke at all versus direct third-party usage. Until
use cases exist, selecting a provider would be guessing. What is needed to
unblock:

1. The concrete outbound work consumers actually need (service APIs,
   downloads, uploads, event feeds, bidirectional protocols) and rough volume.
2. Sync or async preference per consumer (the plan prefers a narrowly scoped
   async client; sync wrappers that block an event loop are excluded).
3. Whether picoke should add value (bounded buffering, cancellation,
   ownership) or whether direct library usage suffices.

## HTTP provider inventory

Versions checked against the PyPI JSON API on 2026-12-08; third-party
benchmark claims are host-specific and are not treated as evidence.

| Provider | Version / Python floor | Model | License | Notes |
|---|---|---|---|---|
| `httpx` | 0.29.0, `>=3.10` (PyPI) | sync + async, HTTP/2 via h2 | BSD-3-Clause | One API for both models; 5 s default timeout; typed response ownership; lazy-importable |
| `aiohttp` | 3.14.5, `>=3.10` (PyPI) | async-only | Apache-2.0 | Client + WebSocket + server in one package; heavy dependency tree (multidict, yarl, frozenlist, aiosignal); C extensions need per-ABI wheels |
| `requests` | (maintenance mode relative to new work) | sync-only | Apache-2.0 | Blocking API conflicts with the plan's async preference; no HTTP/2 |
| `urllib3` | (stdlib-adjacent) | sync + async pools | MIT | Low-level; would push TLS/pool policy onto picoke |

Free-threaded wheel availability for `aiohttp`'s C extensions is unverified;
`httpx` is pure Python and therefore ABI-independent.

## WebSocket provider inventory

| Provider | Version / Python floor | Model | License | Notes |
|---|---|---|---|---|
| `websockets` | 17.4, `>=3.11` (PyPI) | asyncio client + server | BSD-3-Clause | Pure Python; `asyncio.client.connect` API; compression opt-in |
| `aiohttp` | see above | asyncio, client + server | Apache-2.0 | Would collapse both protocols onto one provider, at the cost of its dependency tree |
| `websocket-client` | (sync) | sync-only | Apache-2.0 | Blocking threading model; outside the plan's async preference |

## Provisional reading (not a decision)

- If use cases are async service calls plus optional event feeds: `httpx`
  (HTTP) and `websockets` (WebSocket) are the lowest-dependency pairing; both
  are pure Python, so the base package stays ABI-independent and lazy imports
  keep networking packages out of default installs.
- If consumers need heavy async fan-out or one provider for both protocols:
  `aiohttp` is the candidate, but its C-extension tree must be validated per
  ABI (including free-threaded) before any claim.
- Any choice stays behind an optional extra with lazy imports, per the plan.

Do not treat this table as a selection. The decision, security threat model,
and contract review are separate Phase 0 outputs that require the use cases
above.