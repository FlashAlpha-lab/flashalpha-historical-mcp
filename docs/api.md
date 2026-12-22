# FlashAlpha Historical MCP — Tool Reference

This document mirrors the underlying REST API at `https://historical.flashalpha.com`.
Human-readable docs: [Historical API](https://flashalpha.com/docs/historical-api?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=api-reference).

Every analytics tool below takes:

- `apiKey` (string, required) — same FlashAlpha API key used for live
- `at` (string, required) — as-of timestamp:
    - `"yyyy-MM-ddTHH:mm:ss"` — minute-level (ET wall-clock)
    - `"yyyy-MM-dd"` — defaults to 16:00 ET (session close)

---

## Response envelope

Every response carries `endpoint_version` plus two provenance objects in the same shape:

- **`archive_as_of`** - the vintage of the archive rows actually replayed for the
  timestamp requested, reported separately per data class (`equity_feed`,
  `equity_options_feed`, `index_feed`, `index_options_feed`, `futures_feed`,
  `futures_options_feed`, `flow_feed`, `oi_feed`, `macro_feed`, plus `node`).
- **`data_as_of`** - the live-feed counterpart, all `null` here, because a replay node
  reads the archive and consumes no live feed. It is still returned so the envelope has
  one shape across the live and historical services.

`archive_as_of` is what makes an archive gap detectable: request a moment with no row and
the query returns the most recent earlier row, and nothing else in the response
distinguishes the two. Point-in-time work should read it and drop or flag observations
whose inputs precede the requested instant by more than the study tolerates.

`oi_feed` trailing by a session is correct rather than a gap: settled open interest is
published once per session, so the newest figure that existed at any intraday moment is
the prior close.

Full reference: <https://flashalpha.com/docs/lab-api-overview#response-envelope>

## Coverage

### `get_historical_coverage`

Lists every covered symbol with its date range, healthy day count, and gap
breakdown.

| Param | Type | Required | Description |
|---|---|---|---|
| `apiKey` | string | yes | |
| `symbol` | string | no | Filter to a single symbol |

---

## Market Data

### `get_historical_stock_quote`

Stock bid/ask/mid/last at the requested minute.

### `get_historical_option_quote`

Option quote(s) + greeks + OI at the minute.

| Param | Type | Required | Description |
|---|---|---|---|
| `apiKey` | string | yes | |
| `symbol` | string | yes | |
| `at` | string | yes | |
| `expiry` | string | no | `yyyy-MM-dd` |
| `strike` | number | no | |
| `type` | string | no | `C` / `Call` / `P` / `Put` |

**Known gaps:** `bidSize` / `askSize` / `volume` always `0`. `svi_vol`
always `null` (`svi_vol_gated: "backtest_mode"`).

### `get_historical_surface`

50×50 implied-vol surface grid (tenor × log-moneyness). Returns 404
`insufficient_data` for sparse historical days (pre-2018 low-volume symbols).

---

## Exposure Analytics

### `get_historical_gex` / `get_historical_dex` / `get_historical_vex` / `get_historical_chex`

Greek exposure by strike (gamma / delta / vanna / charm).

| Param | Required | Description |
|---|---|---|
| `apiKey` | yes | |
| `symbol` | yes | |
| `at` | yes | |

**Known gaps:** `call_volume` / `put_volume` always `0`; `call_oi_change` /
`put_oi_change` always `null`.

### `get_historical_exposure_summary`

Net GEX/DEX/VEX/CHEX, gamma flip, regime, ±1% hedging, 0DTE contribution,
verbal interpretations.

### `get_historical_levels`

Gamma flip, max +/- gamma, call/put walls, highest-OI strike, 0DTE magnet.

### `get_historical_narrative`

Verbal analysis + prior-day GEX comparison + VIX context. `gex_change` pulls
the previous trading day's net GEX; `vix` is the closing value for the
trading day of `at`.

**Known gap:** `narrative.data.top_oi_changes` is always an empty array.

### `get_historical_zero_dte`

0DTE-specific analytics — regime, expected move, pin risk, hedging, decay,
flow, levels, strikes. `time_to_close_hours` is computed from `at` against
16:00 ET on the same day, so theta and greek-acceleration values are
minute-accurate.

| Param | Required | |
|---|---|---|
| `apiKey` / `symbol` / `at` | yes | |
| `strike_range` | no | Strike-pct band around spot |

**Known gap:** intraday 0DTE greeks (delta/gamma/theta/iv) often `0` / `null`
for very-near-expiry contracts at minute resolution.

---

## Max Pain

### `get_historical_max_pain`

Strike-by-strike pain curve, OI breakdown, dealer alignment, expected move
context, pin probability, multi-expiry calendar.

---

## Composite

### `get_historical_stock_summary`

The big one — price, vol (ATM IV, HV20, HV60, VRP, 25d skew, IV term),
options flow, full exposure block, macro context.

**Known gaps:** `total_call_volume` / `total_put_volume` / `pc_ratio_volume`
all `0` / `null`. `macro.vix_futures` / `fear_and_greed` always `null`.

---

## Volatility

### `get_historical_volatility`

Realized vol ladder (5/10/20/30/60d), IV-RV spreads, skew profiles per
expiry, term structure, IV dispersion, GEX/theta by DTE bucket.

### `get_historical_advanced_volatility`

SVI parameters, forward prices, total variance surface, arbitrage flags,
variance swap fair values, greek surfaces (vanna/charm/volga/speed). Alpha only.

---

## VRP

### `get_historical_vrp`

Alpha only. VRP dashboard with **date-bounded** percentile history — only snapshots
dated strictly before `at` are included, so percentile and z-score reflect
what was knowable at that moment (no future leakage).

**Known gap:** `macro.hy_spread` is currently a fixed `3.5` on historical
responses (the high-yield spread isn't yet served by the historical macro
feed).

---

## Errors

| Status | Code | When |
|---|---|---|
| 400 | `invalid_at` | Missing or malformed `at` |
| 401 | — | Bad `apiKey` |
| 403 | `tier_restricted` | Free or Basic key; an Alpha-only tool, or a date older than 12 months, on Growth (`required_plan: "Alpha"` plus `earliest_date` for a date limit) |
| 404 | `symbol_not_found` | Symbol has no data at `at` |
| 404 | `no_coverage` | Symbol not in historical dataset |
| 404 | `no_data` | `(symbol, at)` outside coverage / inside gap |
| 404 | `insufficient_data` | Surface grid too sparse |
| 429 | — | Daily quota exhausted (shared with live) |
| 429 | `concurrency_limit` | More than 4 historical requests in flight for the account |

---

## Notes

- **Timezone:** stored `at` values are ET wall-clock. Don't shift by UTC offset.
- **Quota:** Historical calls share your daily plan quota with the live API. Up to 4 run at once per account; more return `429 concurrency_limit`.
- **Latency:** simple lookups ~50-300 ms; full `adv_volatility` /
  `stock_summary` ~500-1500 ms on cold hits.
