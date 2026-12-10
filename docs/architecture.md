# Architecture & Specification

Code comments throughout `config.py`, `data/`, `app.py`, and `tests/` cite
the requirement IDs defined here (`FR-06`, `NFR-02`, `§3`, `§8`, `Risks §9`)
so searching for an ID finds its context.

## Scope

Single-page Streamlit dashboard for personal macro, volatility, and sentiment
monitoring. Solo use, minimal infrastructure, zero recurring cost.

Out of scope: portfolio tracking, trade execution, PnL, authentication, and
any persistent storage beyond the session cache.

## Requirements

### Functional (`FR`)

| ID | Requirement |
|----|-------------|
| FR-01 | Loads all indicators on startup with the latest available data. |
| FR-02 | Each tile shows current value, previous-close delta (abs + %), and a 90-day sparkline. |
| FR-03 | Global lookback selector: 1M / 3M / 6M / 1Y / 5Y. |
| FR-04 | Auto-refresh on a configurable interval (default 15 min) plus a manual refresh button. |
| FR-05 | Per-indicator threshold alerts, configured in `config.py`, overridable in the sidebar. |
| FR-06 | Graceful degradation: one failed source shows an error badge; the rest still render. |
| FR-07 | Sidebar shows per-source data-freshness timestamps. |

### Non-functional (`NFR`)

| ID | Requirement |
|----|-------------|
| NFR-01 | Full render < 10 s cold, < 2 s cached. |
| NFR-02 | `st.cache_data` TTL per source: yfinance 15 min, FRED 6 h, scrapers 1 h. |
| NFR-03 | 3 retries with exponential backoff; fall back to the last good value on failure. |
| NFR-04 | Runs on Python 3.11+ / any OS; no compiled dependencies. |
| NFR-05 | Tickers, series IDs, thresholds, and scrape selectors all externalised in `config.py`. |

## Indicators & data-source notes (`§3`)

The 8 indicators (see `README.md`) correspond to `§3` in the data layer's
code comments. Alert thresholds (`FR-05`) are configured in `config.py` and
can be overridden live from the sidebar.

> **Put/Call note:** CBOE retired the public CSV feed, so `fetch_putcall`
> scrapes the total ratio out of the daily market-statistics page's
> server-rendered payload (`PUTCALL_URL` / `PUTCALL_RATIO_LABEL`). The page
> has no bulk history feed, so the recent window (capped at
> `PUTCALL_HISTORY_DAYS`) is backfilled by querying each weekday's `?dt=`
> page concurrently and de-duplicating by the page's own trade date
> (`Risks §9`: no interpolation). Each day is a full-page fetch, so the
> window is kept modest and cached for `TTL_SCRAPE` (1 h).

## Layout & repository structure

Data fetching is isolated in `data/`, one module per source and
Streamlit-agnostic; `app.py` is the UI plus the cached `load_all()` loader
that applies the per-source TTLs (`NFR-02`). Each source is fetched and
cached once at the longest lookback (5Y) and trimmed to the selected
lookback in the UI, so switching lookback never refetches.

```
config.py          # Tickers, series IDs, TTLs, thresholds, scrape selectors, FRED key resolver
data/
  base.py          # FetchResult contract + with_retry decorator + utcnow
  yf.py            # yfinance fetchers: fetch_price, fetch_sp500
  fred.py          # Generic FRED fetcher: fetch_fred (EM spread, Brent spot)
  scrape.py        # Scrapers: fetch_cape (multpl.com), fetch_putcall (CBOE)
app.py             # Streamlit UI: cached load_all() loader + §8 layout
startup.sh         # App Service launch command (Streamlit on $PORT)
scripts/
  azure-provision.sh   # One-time az CLI infra provisioning
.github/
  dependabot.yml   # Weekly grouped pip + Actions update PRs (7-day release cooldown)
.github/workflows/
  ci.yml           # black --check + ruff check + pytest, on push & PRs
  deploy.yml       # Deploy to App Service after successful main CI
.streamlit/
  config.toml      # Committed prod settings (headless, theme, no usage stats)
tests/
  fixtures/        # Captured CAPE + Put/Call page HTML samples
  test_scrape.py   # Offline unit tests for both scrapers (Risks §9)
  test_yf.py       # S&P 500 200-day MA lead-in
  test_fred.py     # FRED fetcher: parsing, trimming, key redaction
  test_base.py     # Retry policy (which errors are retried)
  test_config.py   # FRED key lookup
  test_app.py      # Formatting, stale fallback, loading, lookback, refresh cooldown
smoke_m1.py        # Throwaway verification: exercises the yfinance + FRED fetchers
requirements.txt   # Pinned direct dependencies
ruff.toml          # Ruff lint rules (explicit; formatting is Black)
```

Local-only (gitignored, not deployed):

```
.streamlit/secrets.toml   # FRED_API_KEY (on Azure this is an App Setting)
```

## UI layout (`§8`)

Streamlit wide mode:

- **Top row:** four `st.metric` tiles with sparklines (VIX, DXY, EUR/USD, Brent).
- **Second row:** S&P 500 vs 200-day MA chart | Shiller CAPE value + historical line.
- **Third row:** Put/Call bar chart | EM spread area chart.
- **Sidebar:** lookback selector, manual + auto refresh, threshold overrides, data-freshness timestamps.

## Data contract, freshness & caching

Every fetcher returns a uniform `FetchResult` (`value`, `previous`, `series`,
`timestamp`, `ok`/`error`, `stale`) so the UI renders success, error badges
(`FR-06`), and freshness signals (`FR-07`) the same way for all sources.

- **`timestamp`** is the as-of date of the data itself (a trading day /
  series date), shown under every tile; it turns into an amber "OUTDATED"
  badge when older than the indicator's `max_age_days` in `config.py` (4 days
  for daily market data, 14 for Brent, 45 for monthly CAPE).
- **`fetched_at`** is the wall-clock UTC time the fetcher last retrieved the
  data; the sidebar's "Data freshness" caption shows the oldest one per
  source.
- **Short history:** when a source has no history back to the selected
  lookback (CBOE Put/Call is backfilled about three weeks; FRED carries about
  three years of the EM spread), the panel states where its history starts.
- **Stale fallback & throttling:** when a refresh fails, `app.load_all()`
  falls back to the session's last good result marked `stale` (`NFR-03`) and
  the tile shows an amber staleness badge (`Risks §9`); a source that has
  never succeeded gets the error badge. Failures are not memoized by
  `st.cache_data` (cached loaders raise), so a recovered source comes back on
  the next rerun instead of waiting for the source TTL; retries of a
  still-down source are throttled to one per `FAILURE_RETRY_SECONDS` (60 s).
- **Manual refresh cooldown:** "Refresh now" bypasses the failure throttle
  and clears the data caches shared by every visitor, so it is limited to
  once per `REFRESH_COOLDOWN_SECONDS` (5 min) across all sessions.

## Risks & mitigations (`Risks §9`)

| Risk | Impact | Mitigation |
|------|--------|------------|
| Scrape breakage | multpl.com or CBOE changes HTML structure. | Pin selectors in `config.py`; a unit test per scraper; surface parse failures as an error badge. |
| Rate limiting | yfinance or FRED throttles requests. | Cache aggressively; respect TTLs; retry with backoff. |
| Data gaps | CAPE updates monthly; CBOE P/C is EOD only. | Show a staleness badge; never interpolate. |
