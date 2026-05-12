# Short Squeeze Scanner

> A structured 4-pillar screening engine that scans US equities daily for pre-squeeze setups, with automated Telegram delivery and an optional LLM qualitative validation layer.

![Status](https://img.shields.io/badge/Status-Running%20Daily-2ea44f)
![License](https://img.shields.io/badge/License-Methodology%20Public-5a5a5a)
![Universe](https://img.shields.io/badge/Universe-US%20Equities%20(NYSE%20%2B%20NASDAQ)-1f6feb)
![Cadence](https://img.shields.io/badge/Cadence-Daily%20(Mon%E2%80%93Fri%20close)-1f6feb)

---

## 🟢 Live Status

**The scanner runs unattended on an automated schedule via GitHub Actions, Monday to Friday at 23:30 UTC (18:30 EST, after US market close).** Each run completes in approximately 25 minutes and delivers a structured alert digest to a private Telegram channel.

- **Trigger:** `cron: "30 23 * * 1-5"` (23:30 UTC, after US market close) plus a `workflow_dispatch` manual trigger
- **Runtime cap:** 30 minutes per job (`timeout-minutes: 30`)
- **Modes available:** `full` (broad scan, no LLM), `ticker` (single-ticker deep dive with LLM), `analyze-scan` (LLM analysis of the last full scan's qualified tickers)
- **Persistence:** SQLite database cached between runs; scan artefacts retained for 30 days
- **Secrets:** Telegram bot token, chat ID, SEC user-agent, and Gemini API key are stored as GitHub repository secrets and never committed

This is production-grade automation, not a notebook prototype. The full chain — universe screening, data enrichment, scoring, optional LLM validation, and delivery — runs without manual intervention.

---

## Executive Summary

The screener detects pre-squeeze setups in US equities by combining four orthogonal signal layers: short-side structural pressure, institutional positioning, the divergence between the two, and a confirmation track of six technical indicators. Unlike a generic short-interest filter, the engine is built around the central thesis that elevated short interest alone is noise — the actionable signal is the *combination* of high SI with active institutional accumulation, optionally amplified by a technical breakout context. The optional LLM qualitative layer (Google Gemini) re-reads each qualified candidate to flag idiosyncratic risks (pending dilutions, sector-wide headwinds, recent news flow) that pure numerical scoring cannot capture. The output is a ranked, structured Telegram digest with per-pillar breakdowns, designed to be consumed in under a minute.

---

## Methodology — The 4-Pillar Framework

The framework consists of **three fundamental pillars scoring out of 10, plus a fourth pillar acting as a technical timing bonus scoring out of 3**. The fundamental score gates the signal; the technical bonus amplifies it. The display format is therefore always **`fundamental / 10 + technical bonus / 3`**.

### Pillar 1 — Short-Side Structure (4 pts max)

The static structural conditions required for a squeeze: a crowded short trade, a slow cover dynamic, and an expensive borrow.

| Sub-indicator | Threshold | Points |
|---|---|---|
| 1.1 Short % of Float > 30% | Full credit; partial (0.75) at 25–30% | 1.5 pt |
| 1.2 Days to Cover > 7 | Full credit; partial (0.75) at 5–7 | 1.5 pt |
| 1.3 Borrow Rate > 30% annualised | All-or-nothing | 0.5 pt |
| 1.4 Utilisation > 80% | All-or-nothing | 0.5 pt |

### Pillar 2 — Institutional Positioning (4 pts max)

The active conviction signal from informed participants — institutions accumulating and the options market positioning bullishly.

| Sub-indicator | Threshold | Points |
|---|---|---|
| 2.1 Institutional accumulation (Inst Trans > 0 or holders delta > 0 via SEC 13F) | Full credit on positive flow | 1.5 pt |
| 2.2 Call Open Interest rising > 20% since previous snapshot | Full credit; partial (0.5) on any positive change | 1.0 pt |
| 2.3 Put/Call ratio < 0.7 | Full credit; partial (0.5) at 0.7–1.0 | 1.0 pt |
| 2.4 Unusual options activity (vol/OI anomaly) | All-or-nothing | 0.5 pt |

### Pillar 3 — Divergence Signal (2 pts max)

The methodological centrepiece. This pillar awards full credit only if **shorts are elevated AND institutions are accumulating at the same time**. High SI alone is noise; institutional accumulation alone is unrelated to squeeze risk. The combination is what defines a pre-squeeze candidate. Partial credit (1 pt) is granted when one condition is fully met and the other is partial.

### Pillar 4 — Technical Timing Bonus (3 pts BONUS, separate track)

A confirmation layer that does not gate the signal but amplifies it when fundamentals and technicals align. Six indicators, computed on 120 trading days of OHLCV history:

| Indicator | Role | Points |
|---|---|---|
| TTM Squeeze (Bollinger inside Keltner) | Compression detection — `squeeze_on`, `squeeze_just_fired` | 0.75 pt |
| OBV Divergence | Silent accumulation (price stagnant/down while OBV rises) | 0.5 pt |
| Keltner Breakout | Trigger (close above KC upper band) | 0.5 pt |
| Volume Spike (> 2.5× SMA20) | Breakout confirmation | 0.5 pt |
| RSI Momentum Shift (prior 38–57 → current ≥ 58) | Directional confirmation | 0.25 pt |
| VWAP Reclaim | Buyer control restored | 0.5 pt |

The total is capped at 3 points.

### Signal Tiers

| Tier | Rule |
|---|---|
| 🔴 **STRONG** | Fundamental ≥ 7, **or** fundamental ≥ 6 with technical bonus ≥ 2 |
| 🟡 **MODERATE** | Fundamental ≥ 5 |
| ⚪ **WEAK** | Fundamental < 5 |

The `signal` field is anchored on the fundamental score; the technical bonus only escalates a borderline 6/10 fundamental to STRONG when confirmation is present.

---

## System Architecture

```mermaid
graph LR;
    A[Finviz<br/>Universe Screening] --> B[Data Enrichment<br/>yfinance + SEC EDGAR];
    B --> C[4-Pillar<br/>Scoring Engine];
    C -.optional.-> D[Gemini LLM<br/>Qualitative Layer];
    C --> E[Telegram<br/>Alert Channel];
    D -.-> E;
```

Finviz produces the initial candidate universe (short-float filter at the configured threshold). yfinance and SEC EDGAR enrich each candidate with fundamentals, options chains, and institutional ownership deltas. The scoring engine computes the four pillars and assigns a signal tier. Qualified candidates are optionally passed to the Gemini qualitative layer before being formatted and delivered via the Telegram Bot API.

---

## Tech Stack

- **Core:** Python 3.12, Pandas, NumPy
- **Data Sources:** Finviz (initial universe screening on short interest, market cap, volume filters), yfinance (OHLCV history, fundamentals, options chains), SEC EDGAR (Form 13F filings, institutional ownership deltas, optional 13D activity check)
- **LLM Layer:** Google Gemini (`gemini-2.5-flash`) — optional qualitative validation with conviction threshold and TTL cache
- **Storage:** SQLite (daily scan persistence, options snapshots for delta computation)
- **Delivery:** Telegram Bot API (HTML-formatted multi-message digest)
- **Orchestration:** GitHub Actions (cron + `workflow_dispatch` with `mode` and `ticker` inputs)
- **CLI tooling:** Rich (console tables, panels), `python-dotenv`, `schedule`

---

## Sample Output

Below is the format of an automated daily alert as delivered via Telegram — ticker name and specific values anonymised:

```
──────────────────────────────
🔴 FORT  TICKER_X
──────────────────────────────

💰 $12.40  ·  🏢 N/D  ·  📊 $850M
📍 Phase: 🔄 COMPRESSION

Score fondamental
███████████░░░░  7.5/10
Bonus technique
█████░░░  +1.8/3 ⚡

🟢 PILIER 1 — Structure VAD  (3.5/4)
   ███████████████░░░░░
   · Short Float: ✅ 34.0%
   · Days to Cover: ✅ 9.2j
   · Borrow Rate: ✅ 41.0%
   · Utilisation: N/D

🟢 PILIER 2 — Positionnement Institutionnel  (3.0/4)
   ████████████████░░░░
   · Inst Accumulation: ✅ Inst Trans +2.0%
   · Call OI Change: ✅ +35%
   · Put/Call Ratio: ✅ 0.55 (< 0.7 = bullish)
   · Unusual Activity: ❌ Aucune

🟡 PILIER 3 — Divergence VAD vs Institutionnels  (1.0/2)
   █████████░░░░░░░░░░░
   · Divergence: ⚠️ Partielle — inst. accumulant, SI modéré

🟡 PILIER 4 — Indicateurs Techniques  (1.8/3)
   ████████░░░
   · Squeeze: 🔄 COMPRESSION active (12 barres)
   · OBV: ✅ Divergence haussière (OBV ↗, Prix ↘)
   · Keltner: — Close $12.40 vs KC Upper $12.85
   · Volume: — Volume 1.4x la moyenne
   · RSI: ✅ Momentum shift — RSI 62 (était 48)
   · VWAP: ✅ Prix au-dessus du VWAP ($12.20)

🎯 CONVICTION HAUTE
Quant + IA convergent. Setup actionnable.
```

The exact pillar labels, progress bars, emojis, and per-sub-indicator markers (✅ / ⚠️ / ❌) mirror what is delivered in production. Numerical values shown above are illustrative rounded figures, not a real alert.

---

## Operational Notes

The figures below are operational observations from running the system, not backtested performance metrics.

- **Universe size:** variable; US equities (NYSE + NASDAQ) filtered by short-interest tier, a minimum market-cap floor, and a volume floor — Finviz dramatically reduces the downstream API call count to yfinance and SEC EDGAR
- **Average detected setups per scan:** 60–90 candidates surviving the pre-scoring filters, varying with market conditions
- **Typical distribution:** roughly 25–30 STRONG and 50–60 MODERATE signals per scan
- **Runtime per scan:** approximately 25 minutes (within the 30-minute job timeout)
- **Manual single-ticker analysis:** available via `workflow_dispatch` with `mode = ticker` and a `ticker` input, which runs the full pipeline plus the Gemini qualitative layer on the chosen symbol
- **LLM-on-demand:** `mode = analyze-scan` reprocesses the last scan's qualified tickers through the Gemini layer without re-running the screener

The screener is a *signal discovery tool*, not a strategy backtest. There is no documented "win rate" or "hit rate" — the output is a watchlist, not a trade list.

---

## Code Access

The methodology is fully documented in this repository (this README plus [`ARCHITECTURE.md`](ARCHITECTURE.md)). The production source code — Finviz scraper, EDGAR client, scoring engine, technical indicator module, Telegram formatter, and LLM analyzer — is available for technical review during interviews. Frame: *the scoring framework is published openly; the production code is available on request for verified recruiters.*

---

## Contact

- **LinkedIn:** _https://www.linkedin.com/in/aymeric-faure-30536623b/_
- **Email:** _aymerica.faure@gmail.com_
