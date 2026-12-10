# Market Indicators Live Dashboard

A single-page Streamlit dashboard for near-real-time monitoring of key macro,
volatility, and sentiment indicators. Built for personal use with minimal
infrastructure and zero recurring cost.

## Indicators

| Indicator | Symbol / Series | Source | Frequency | Display | Default Alert |
|-----------|-----------------|--------|-----------|---------|---------------|
| VIX | `^VIX` | yfinance | Near-RT | Metric tile + sparkline | > 30 |
| DXY (USD Index) | `DX-Y.NYB` | yfinance | Near-RT | Metric tile + sparkline | — |
| EUR/USD | `EURUSD=X` | yfinance | Near-RT | Metric tile + sparkline | — |
| Brent Crude Spot | `DCOILBRENTEU` | FRED API | Daily | Metric tile + sparkline | — |
| S&P 500 vs 200-day MA | `^GSPC` | yfinance | Daily | Dual-line (price + MA) | — |
| Shiller CAPE | multpl.com | HTML scrape | Monthly | Value + historical line | > 35 |
| Put/Call Ratio (CBOE Total) | CBOE daily stats | HTML scrape | Daily (EOD) | Bar chart + 10-day avg | > 1.0 |
| EM Corporate Bond Spread | `BAMLEMCBPIOAS` | FRED API | Daily | Area chart + threshold | > 500 bps |

Alert thresholds live in `config.py` and can be overridden live in the
sidebar. Global lookback (1M / 3M / 6M / 1Y / 5Y), auto-refresh, and
per-source freshness timestamps are also controlled from the sidebar.

## Quick start

Requires Python 3.11+.

```bash
pip install -r requirements.txt
streamlit run app.py
```

The EM-spread and Brent tiles use a free
[FRED API key](https://fred.stlouisfed.org/docs/api/api_key.html) supplied
via `FRED_API_KEY` (environment variable or `.streamlit/secrets.toml`).
Without it those two tiles degrade gracefully while the rest of the
dashboard works normally.

## Development

```bash
pytest                 # unit tests
black .                # format Python code
ruff check .           # lint (rules in ruff.toml)
python smoke_m1.py     # live check of yfinance + FRED fetchers
```

Built with Streamlit, Plotly, yfinance, BeautifulSoup, and Tenacity (pinned
versions in `requirements.txt`).

## Documentation

- [Architecture & specification](docs/architecture.md) — requirement IDs (`FR-*`, `NFR-*`, `§3`, `§8`, `Risks §9`), layout, caching, and data-source notes
- [Deployment](docs/deployment.md) — Azure App Service provisioning and OIDC CI/CD workflow
