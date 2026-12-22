# FlashAlpha Historical MCP Server — Point-in-Time Options Analytics for AI Assistants

Connect Claude, Cursor, Windsurf, or any MCP-compatible AI assistant to the
**FlashAlpha Historical API** — point-in-time replay of the live analytics
endpoints. Ask in natural language what GEX, gamma flip, VRP, narrative, max
pain, or the full stock summary looked like at **any minute back to
2017-01-03**.

> Companion to [`flashalpha-mcp`](https://github.com/FlashAlpha-lab/flashalpha-mcp)
> (live data). Same API key, same response shapes — every tool here just adds
> a required `at` parameter.

> **Point-in-time replay since 2017.** Backtest dealer positioning (GEX, VRP,
> vanna/charm, max pain) at any minute since 2017-01-03, then trade the same
> endpoints live. No look-ahead, no training-serving skew. The Historical API
> starts at the **Growth tier** (the last 12 months); **Alpha** covers the full archive.

---

## What Is This

This repository provides documentation, setup, and test scripts for the
FlashAlpha **Historical** MCP server. The server itself runs at
`https://lab.flashalpha.com/mcp`, the same endpoint as the live tools, and is not open source. It exposes
historical replay tools, named `get_historical_*`, through the Model Context Protocol so AI assistants
can answer point-in-time questions like:

> *"What did SPY dealer positioning look like at the COVID-crash close on
> March 16, 2020?"*

> *"How did the gamma flip move during the Aug 5, 2024 unwind?"*

> *"What was the VRP percentile and harvest score on Jan 9, 2025 at 14:30?"*

> *"Replay every Friday close in Q1 2024 and tell me on which days dealers
> were short gamma."*

Backed by the minute-level archive: option quotes, stock minute-bars, EOD OI, SVI and macro series. `get_historical_coverage` lists each symbol's dates.

---

## Server URL

```
https://lab.flashalpha.com/mcp
```

- **Transport:** Streamable HTTP
- **Protocol version:** MCP 2025-03-26
- **Auth:** API key passed as a parameter on each tool call

---

## Quick Setup

### Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS)
or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "flashalpha-historical": {
      "type": "http",
      "url": "https://lab.flashalpha.com/mcp"
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add flashalpha-historical --transport http https://lab.flashalpha.com/mcp
```

### Cursor

Open **Settings > MCP** and add:

```json
{
  "flashalpha-historical": {
    "transport": "http",
    "url": "https://lab.flashalpha.com/mcp"
  }
}
```

See `examples/cursor_settings.json`.

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "flashalpha-historical": {
      "type": "http",
      "url": "https://lab.flashalpha.com/mcp"
    }
  }
}
```

### Windsurf

Open **Cascade > MCP Servers** and add:

```json
{
  "flashalpha-historical": {
    "transport": "http",
    "url": "https://lab.flashalpha.com/mcp"
  }
}
```

---

## Authentication

Every tool call requires an `apiKey` parameter — same key as live FlashAlpha.
Historical validates against the same user table. **Growth** covers the last
12 months on the tools Growth has live. **Alpha** covers the full archive and the
Alpha-only tools (`get_historical_vrp`, `get_historical_advanced_volatility`).
A Growth call for a date older than 12 months returns `403 tier_restricted` with
`required_plan: "Alpha"` and `earliest_date`. Historical calls count toward your daily limit, shared with the live API. Up to 4 run at once per account; more return
`429 concurrency_limit`.

```
apiKey: "fa_your_key_here"
```

Get a free key at [flashalpha.com](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=authentication).

---

## Available Tools

Every analytics tool takes a required `at` parameter:

- `at: "2026-03-05T15:30:00"` — minute-level (ET wall-clock)
- `at: "2026-03-05"` — resolves to the session close: 15:55 ET for exposure tools such as `get_historical_gex`

| Tool | Description |
|---|---|
| `get_historical_coverage` | Coverage table — every covered symbol with date range, healthy days, gaps |
| `get_historical_stock_quote` | Stock bid/ask/mid/last at the minute |
| `get_historical_option_quote` | Option quote(s) + greeks + OI at the minute (filter by `expiry`/`strike`/`type`) |
| `get_historical_surface` | 50×50 IV surface grid (tenor × log-moneyness) |
| `get_historical_gex` | Gamma exposure by strike |
| `get_historical_dex` | Delta exposure by strike |
| `get_historical_vex` | Vanna exposure by strike |
| `get_historical_chex` | Charm exposure by strike |
| `get_historical_exposure_summary` | Net GEX/DEX/VEX/CHEX, gamma flip, regime, ±1% hedging, 0DTE contribution |
| `get_historical_levels` | Gamma flip, call/put walls, max +/- gamma, highest-OI strike |
| `get_historical_narrative` | Verbal analysis + prior-day GEX comparison + VIX context |
| `get_historical_zero_dte` | 0DTE expected move, pin risk, hedging, decay, flow |
| `get_historical_max_pain` | Pain curve, OI breakdown, dealer alignment, pin probability |
| `get_historical_stock_summary` | Composite — price, vol, flow, exposure, macro |
| `get_historical_volatility` | Realized-vs-implied ladder, skew profiles, term structure |
| `get_historical_advanced_volatility` | Alpha. SVI parameters, variance surface, arbitrage flags, variance swap fairs |
| `get_historical_vrp` | Alpha. VRP dashboard with leak-free percentiles (date-bounded) |

See [`docs/api.md`](docs/api.md) for full parameter & response shapes.

---

## Example Prompts

```
> What was SPY's gamma flip relative to spot at 15:30 ET on March 16, 2020?

> Compare SPY's exposure regime at the close of every trading day in
  March 2020. Flag transitions between positive_gamma and negative_gamma.

> Pull the VRP dashboard for SPY on 2024-08-05 at 14:00 ET. What was the
  z-score, harvest score, and dealer flow risk?

> Show me SPY's max pain strike at every Friday close in 2024 and how
  often spot landed within 1% of it.

> What did the 0DTE chain look like 30 minutes before the FOMC announcement
  on 2024-09-18?
```

### Sample tool call

Ask *"What did AAPL gamma exposure look like at 11:30 ET on March 20, 2026?"* and
the assistant calls `get_historical_gex`:

```json
{
  "name": "get_historical_gex",
  "arguments": {
    "symbol": "AAPL",
    "at": "2026-03-20T11:30:00",
    "apiKey": "fa_your_key_here"
  }
}
```

> Sample response, trimmed. Values are illustrative, not market data. Your key returns live numbers in the same shape.

```json
{
  "symbol": "AAPL",
  "underlying_price": 250.0,
  "as_of": "2026-03-20T11:30:00",
  "gamma_flip": 246.5,
  "gamma_flip_status": "available",
  "net_gex": 412500000,
  "net_gex_label": "positive",
  "strikes": [
    {
      "strike": 245.0,
      "call_gex": 38200000,
      "put_gex": -51700000,
      "net_gex": -13500000,
      "call_oi": 8400,
      "put_oi": 11300
    },
    {
      "strike": 250.0,
      "call_gex": 96400000,
      "put_gex": -42100000,
      "net_gex": 54300000,
      "call_oi": 21500,
      "put_oi": 9200
    },
    {
      "strike": 255.0,
      "call_gex": 71800000,
      "put_gex": -9600000,
      "net_gex": 62200000,
      "call_oi": 16900,
      "put_oi": 2300
    }
  ],
  "endpoint_version": "2026.12.04",
  "archive_as_of": {
    "equity_feed": "2026-03-20T15:30:00Z",
    "equity_options_feed": "2026-03-20T15:30:00Z",
    "oi_feed": "2026-03-19T20:00:00Z"
  }
}
```

The full result lists every strike. `archive_as_of` shows when the replayed rows were
stored; see [Data provenance](#data-provenance-data_as_of-and-archive_as_of) below.

---

## sell-window replay: what did it say on any session since 2018?

[sell-window](https://flashalpha.com/docs/lab-api-strategies-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=sell-window) answers "should you sell options today?" every session for SPY, QQQ and IWM. More than 5 million backtests led to this one endpoint. The replay is a REST route and an SDK method, not an MCP tool on this server, so call it directly:

```bash
curl "https://historical.flashalpha.com/v1/strategies/sell-window/SPY?at=2026-10-16T09:35:00" \
  -H "X-Api-Key: YOUR_API_KEY"
```

`at=<session>T09:35:00` returns the backtest's entry strikes. It needs Growth or higher: Growth covers the last 12 months, Alpha the full archive. The historical SDKs have typed methods. See [flashalpha-historical-python](https://github.com/FlashAlpha-lab/flashalpha-historical-python) for an example.

**Read more:** [historical docs](https://flashalpha.com/docs/historical-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=sell-window) | [trading guide](https://flashalpha.com/articles/complete-guide-trading-sell-window-spy-qqq-iwm?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=sell-window) | [every backtested trade](https://flashalpha.com/articles/sell-window-backtest-every-trade-2018-2026?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=sell-window)

## Data provenance: `data_as_of` and `archive_as_of`

Every tool result carries two provenance objects in the same shape, plus
`endpoint_version` identifying the deployment that produced it.

`archive_as_of` is the vintage of the archive rows **actually replayed** for the timestamp
requested - equity and index spot, their option chains, futures and futures options, the
classified trade tape, settled open interest, and the macro series, each reported
separately because they are stored and replayed independently.

`data_as_of` is the live-feed counterpart and reports `null` for every feed here, because a replay node
reads the archive and consumes no live feed. It is still returned so the envelope has one
shape across the live and historical services, and so a historical result cannot be
mistaken for a live one.

| Field | Data class |
|---|---|
| `node` | Which node answered |
| `equity_feed` | Equity and ETF spot rows |
| `equity_options_feed` | Equity and ETF option quote rows |
| `index_feed` | Index spot rows (SPX, RUT, VIX and the other index roots) |
| `index_options_feed` | Index option quote rows |
| `futures_feed` | Futures price rows |
| `futures_options_feed` | Futures option quote rows |
| `flow_feed` | Classified trade tape rows |
| `oi_feed` | Settled open interest, dated to the prior 16:00 ET close |
| `macro_feed` | VIX, VVIX, SKEW, MOVE, SPX, Fear & Greed |

### Why this matters here

`archive_as_of` is what makes an archive gap detectable. Request a moment with no row and
the query returns the most recent earlier row; nothing else in the result distinguishes
the two, so a backtest can carry stale inputs without ever seeing an error.

That risk is sharper through an MCP client than through an SDK. A model reading a replayed
result has no other way to tell a row stored at the requested instant from one carried
forward across a gap, and will otherwise present both with equal confidence. Point-in-time
work should read `archive_as_of` and drop or flag observations whose inputs precede the
requested instant by more than the study tolerates.

`oi_feed` trailing by a session is correct rather than a gap: settled open interest is
published once per session, so the newest figure that existed at any intraday moment is
the prior close.

A field is `null` when the result did not read that class of data - a GEX call reads
equity spot, the option chain and settled OI, so `futures_feed` being `null` says nothing
about the answer.

Full reference: [response envelope docs](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=data-provenance#response-envelope) and the
[methodology whitepaper](https://flashalpha.com/methodology?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp&utm_content=data-provenance#freshness-reporting).

## Coverage

- **Symbols:** SPY from 2017-01-03 and 200+ other symbols.
- **Range:** dates differ by symbol. Call `get_historical_coverage` for each
  symbol's dates.
- **Granularity:** 1-minute option quotes, greeks, stock bars; EOD OI / SVI /
  macro

---

## Known Gaps from Live (intentional, documented)

- `option_quote.bidSize` / `askSize` / `volume` — always `0`
- `option_quote.svi_vol` — `null` (`svi_vol_gated: "backtest_mode"`)
- `gex.call_volume` / `put_volume` — always `0`; OI changes always `null`
- `narrative.data.top_oi_changes` — empty array
- `stock_summary.macro.vix_futures` / `fear_and_greed` — `null`
- `vrp.macro.hy_spread` — hard-coded `3.5`
- 0DTE intraday greeks (delta/gamma/theta/iv) often `0` / `null`

---

## License

MIT

## Get access

The Historical API starts at the **Growth tier ($299/mo)**, which covers the last 12 months.
The **Alpha tier ($1,499/mo)** covers the full archive, with SPY from 2017-01-03. It replays
GEX, VRP and aggregate vanna and charm exposure at any minute.

Quant teams, prop desks, and vol funds:
**[flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-mcp)**
