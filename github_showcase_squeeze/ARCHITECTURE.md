# Architecture — Short Squeeze Scanner

This document is the technical companion to the [main README](README.md). It describes the daily pipeline, the data-source contracts, the design rationale behind the 4-pillar framework, the exact thresholds used in the technical indicator module, and the CI/CD orchestration. No source code is reproduced.

---

## Pipeline Diagram

The daily run is a linear pipeline triggered by GitHub Actions, with one optional fan-out branch into the LLM qualitative layer and one terminal artefact-upload step. The Mermaid diagram below shows the full flow.

```mermaid
graph LR;
    T[GitHub Actions<br/>cron + workflow_dispatch] --> S[Finviz Screener<br/>universe by SI tier];
    S --> E[Enrichment<br/>yfinance + EDGAR + options];
    E --> P[4-Pillar<br/>Scoring Engine];
    P --> DB[(SQLite<br/>Persistence)];
    P --> N[Telegram<br/>Bot API];
    P -.optional.-> L[Gemini LLM];
    L -.-> N;
    DB --> A[Artefact Upload];
```

Each step writes to the SQLite database before the next runs, so a mid-pipeline failure leaves the database in a consistent state and the next scheduled run resumes from a known starting point. The Gemini branch is conditional: a `full` mode run skips it entirely; a `ticker` or `analyze-scan` mode run invokes it on the qualified candidates only.

---

## Project Structure

The repository follows a strict separation between configuration, data scrapers, analysis logic, alert delivery, and orchestration. The layout below is the on-disk structure of the working project.

```
short-squeeze-scanner/
├── .github/workflows/
│   └── scan.yml               # GitHub Actions — daily cron + manual dispatch
├── config/
│   └── settings.py            # Centralised env-driven configuration (Config class)
├── src/
│   ├── main.py                # CLI entry point — full scan, single-ticker, analyze-scan
│   ├── analysis/
│   │   ├── scoring.py         # 4-pillar scoring engine (PillarScore, TickerScore, score_pillar1..4)
│   │   ├── technical.py       # Pillar 4 — 6 technical indicators (TechnicalSignals dataclass)
│   │   └── llm_analyzer.py    # Gemini qualitative layer
│   ├── scrapers/
│   │   ├── finviz_scraper.py  # Universe screening + per-ticker details (BeautifulSoup)
│   │   ├── edgar_13f.py       # SEC EDGAR full-text search (EFTS) — 13F / 13D
│   │   └── options_flow.py    # yfinance options chains — P/C ratio, OI delta, unusual flow
│   ├── alerts/
│   │   └── telegram_bot.py    # HTML message formatter + Bot API sender
│   └── storage/
│       └── database.py        # SQLite persistence (init, upserts, latest_scores)
├── data/                      # SQLite + scan_*.txt reports (gitignored, restored from cache)
└── pyproject.toml             # Package definition + entry point (scan = src.main:main)
```

The folder boundary between `scrapers/` and `analysis/` is intentional: scrapers expose pure data-fetch functions returning normalised dicts; analysis consumes those dicts without owning any network I/O. This split keeps the scoring logic deterministic and unit-testable against fixtures.

---

## Data Sources

### Finviz — Initial Universe Screening

The entry point of the daily scan. Finviz exposes a tier-based short-float filter (`sh_short_o30`, `sh_short_o25`, `sh_short_o20`, etc.) reachable via its public screener page, which the scraper paginates by 20 rows. The screener returns candidate tickers filtered by short-interest tier; per-ticker enrichment then fetches the Finviz quote page to extract Short Float, Short Ratio (used as Days-to-Cover proxy), Inst Own, Inst Trans, Market Cap, Sector, Avg Volume, and related metrics.

Rate-limit handling: a 1.5-second delay between requests, a 30-second cooldown on HTTP 403 responses, and a 15-page safety cap on screener pagination. No API key required.

This stage dramatically reduces the downstream API call count: without Finviz, the screener would have to call yfinance and SEC EDGAR on the full US equity universe per run.

### yfinance — Per-Ticker Enrichment

yfinance provides two distinct data streams:

- **OHLCV history** for the technical indicator module — 120 trading days at daily resolution (the `LOOKBACK_DAYS` constant in the technical module). This is the input to every Pillar 4 indicator.
- **Options chains** for the options-flow module — the four nearest expirations are aggregated for open interest, volume, put/call ratio, and a volume-to-OI anomaly check (unusual activity proxy). The previous run's call OI is read from SQLite to compute the Call OI delta versus the previous stored snapshot, used in Pillar 2.

### SEC EDGAR — Institutional Flows

The screener uses EDGAR's full-text search API (EFTS) at `efts.sec.gov/LATEST/search-index`, which is free and key-less but requires a User-Agent header with a contact email per SEC policy. Two queries are issued per ticker:

- **13F-HR holder count** for the current and previous filing window, used to derive `holders_delta` and `accumulating` flags that feed Pillar 2 (institutional accumulation) and Pillar 3 (divergence).
- **13D / 13D/A activity** over the last 90 days, used as a context signal for aggressive (>5%) position-building. This flags activist accumulation when present but does not directly score.

Rate-limit handling: 0.25-second delay between requests (well below the SEC's 10 req/s ceiling), 10-second cooldown on HTTP 429, three attempts per request.

---

## The 4-Pillar Framework — Design Rationale

- **Pillar 1 — Static structural conditions.** Captures whether the *raw conditions* for a squeeze exist: a crowded short trade (Short Float), a slow cover dynamic (Days to Cover), and an expensive borrow (Borrow Rate, Utilisation). Borrow Rate and Utilisation are frequently unavailable without an Ortex subscription, so each carries a low weight (0.5 pt each) and the pillar can score well on the two free metrics alone.
- **Pillar 2 — Active institutional conviction.** Captures whether informed participants are positioning *for* a move: 13F holders accumulating, Call Open Interest expanding, the Put/Call ratio compressing below 0.7, and isolated unusual options activity. This is the *demand-side* counterpart to Pillar 1's *supply-side* pressure.
- **Pillar 3 — The divergence trigger.** Elevated short interest alone is not a setup — many heavily shorted stocks deserve to be shorted. Institutional accumulation alone is unrelated to squeeze risk — it is the normal behaviour of a healthy stock. The *combination* — shorts crowded while institutions are buying — is what defines a pre-squeeze candidate. Pillar 3 awards full credit (2 pts) only when both conditions trigger simultaneously, and partial credit (1 pt) when one is fully met and the other is partial.
- **Pillar 4 — Technical timing bonus.** A confirmation layer, intentionally on a separate `/3` track rather than folded into the `/10` fundamental score. The fundamentals identify *what* might squeeze; Pillar 4 identifies *when* the chart confirms it. Because it is a bonus track, a strong fundamental setup is never invalidated by a quiet chart — it is only escalated when the chart agrees.

---

## Technical Indicator Details

All thresholds below are taken directly from the technical indicator module.

| Indicator | Window / Parameters | Trigger |
|---|---|---|
| **Bollinger Bands** | Period 20, std multiplier 2.0 | Inputs to TTM Squeeze |
| **Keltner Channels** | EMA period 20, ATR period 14, ATR multiplier 1.5 | Inputs to TTM Squeeze and Keltner Breakout |
| **TTM Squeeze** | `bb_upper < kc_upper AND bb_lower > kc_lower` | `squeeze_on` when condition holds; `squeeze_just_fired` when prior bar was on and current is off |
| **OBV Divergence** | 14-bar slope window, 20-bar price-range window | Triggered when OBV slope > +0.3 (normalised) AND price slope ≤ +0.2 OR range < 8% |
| **Keltner Breakout** | Close vs KC upper band | `close > kc_upper` on the last bar |
| **Volume Spike** | SMA period 20, multiplier 2.5× | `volume / vol_sma ≥ 2.5` on the last bar |
| **RSI Shift** | Period 14, 5-day lookback | Current RSI ≥ 58 AND RSI 5 sessions prior ∈ [38, 57] |
| **VWAP** | Rolling 5-session typical-price volume-weighted | Current close > rolling VWAP |

The output is a `TechnicalSignals` dataclass exposing both raw values (slopes, ratios, RSI levels) and boolean triggers. A `squeeze_phase` property collapses the indicator state into one of: `BREAKOUT`, `FIRED`, `COMPRESSION`, `ACCUMULATION`, or `NEUTRE`.

---

## CI/CD Workflow

The GitHub Actions workflow at `.github/workflows/scan.yml` defines the production execution:

- **Schedule:** `cron: "30 23 * * 1-5"` — Monday to Friday at 23:30 UTC, equivalent to 18:30 EST (after US market close).
- **Manual trigger:** `workflow_dispatch` with two inputs — `mode` (one of `full`, `ticker`, `analyze-scan`) and `ticker` (only used when `mode = ticker`). The default mode is `full`.
- **Runtime:** Ubuntu latest with Python 3.12, pip-cached install of `pip install -e .` plus numpy. A job-level `timeout-minutes: 30` enforces the per-run budget.
- **Database caching:** the SQLite database at `data/scanner.db` is restored from `actions/cache@v4` keyed on the run number, with `scanner-db-` as the restore-keys prefix. This guarantees that delta computations (Call OI change vs prior run, holders delta vs prior 13F window) have a stable history.
- **Secrets management:** `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `SEC_USER_AGENT`, `GEMINI_API_KEY`, and `ANTHROPIC_API_KEY` are injected from GitHub repository secrets at the step level. None of these values are ever committed to the repository.
- **Artefact upload:** on every run (including failures, via `if: always()`), the scan text reports (`data/scan_*.txt`) and the SQLite database are uploaded as a workflow artefact named `scan-results-<run_number>` with a 30-day retention policy.

The mode dispatcher inside the run step branches on the `mode` input: `ticker` runs `python -m src.main --ticker <SYMBOL> -v`; `analyze-scan` runs `python -m src.main --analyze-scan -v`; any other value falls through to the default `python -m src.main -v` (full scan, no LLM).
