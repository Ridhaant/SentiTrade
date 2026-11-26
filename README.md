<p align="center">
  <img src="docs/assets/sentitrade-3d-hero.svg" alt="SentiTrade 3D Isometric Indian Market NLP Hero" width="100%" />
</p>

<h1 align="center">SentiTrade</h1>

<p align="center">
  <strong>Real-time Indian financial market NLP pipeline &amp; Plotly Dash intelligence cockpit with VADER + domain boosters and ZeroMQ signal streaming.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pytest-17%20%2F%2017%20Passing-15803d?style=for-the-badge&logo=pytest&logoColor=white" alt="17/17 Pytest Passing" />
  <img src="https://img.shields.io/badge/NSE%20Sectors-11%20Classified-0284c7?style=for-the-badge" alt="11 NSE Sectors" />
  <img src="https://img.shields.io/badge/Dedup-SHA--256%2010K%20FIFO-d97706?style=for-the-badge" alt="SHA-256 Dedup" />
  <img src="https://img.shields.io/badge/Dashboard-Plotly%20Dash%20%2Fintel%2F-16a34a?style=for-the-badge" alt="Plotly Dash Intelligence UI" />
</p>

---

## Live Market Intelligence UI Screenshot

<p align="center">
  <a href="docs/screenshots/01_sentiment_dashboard.png">
    <img src="docs/screenshots/01_sentiment_dashboard.png" alt="SentiTrade Live Plotly Dash Market Intelligence Dashboard" width="100%" />
  </a>
</p>

*Captured live from `news_dashboard.py` mounted at `/intel/`: live Nifty50 (`25,884.5`), Sensex (`84,328.59`), USD/INR (`92.43`), and Crude Oil (`84.56`) ticker bar alongside the 11-sector sentiment heatmap (Banking, IT, Pharma, Auto, Energy, Metals, FMCG, Realty, Indices, Telecom, Aviation), FII/DII flows panel, and macro calendar.*

---

## 3D NLP Classification & Broadcast Pipeline

<p align="center">
  <img src="docs/assets/nlp-architecture-3d.svg" alt="SentiTrade 3D Isometric NLP Architecture" width="100%" />
</p>

## 3D SHA-256 Deduplication &amp; Lexicon Scoring Matrix

<p align="center">
  <img src="docs/assets/lexicon-dedup-matrix-3d.svg" alt="SentiTrade 3D O(1) SHA-256 Deduplication and NSE Lexicon Matrix" width="100%" />
</p>

### Skills Applied &amp; Engineering Learnings

| Skill Area | Implemented Techniques &amp; Modules | Key Engineering Takeaway |
| :--- | :--- | :--- |
| **Applied Financial NLP** | VADER valence analyzer + custom NSE/BSE bullish/bearish dictionary + `×1.2` impact multipliers (`sentiment_analyzer.py`) | General-purpose sentiment tools misclassify financial terms like `"rate cut"` or `"SEBI probe"`; pairing VADER with bounded domain boosters (`[-1.0, +1.0]`) yields clean trading signals while keeping deterministic fallback if `vaderSentiment` is absent. |
| **Memory-Bounded Data Structures** | Dual `set` + `collections.deque` bounded 10,000-entry FIFO cache over 16-char `SHA-256` URL digests (`_DedupeCache`) | Using hash-keyed FIFO eviction delivers $O(1)$ duplicate lookups while capping memory growth during continuous RSS polling. |
| **Event-Driven Streaming &amp; UI** | `feedparser` RSS ingestion, ZeroMQ `PUSH` signal streaming (`sentitrade.py`), Plotly Dash `/intel/` heatmap (`news_dashboard.py`) | Decoupling feed ingestion/scoring from visualization over typed `SentimentSignal` dataclasses lets multiple strategy processes consume sector alerts cleanly. |
| **Automated QA** | `17/17` `pytest` specs covering neutral/bullish/bearish boundaries, 11-sector entity tagging &amp; FIFO eviction | Explicit boundary assertions prevent lexicon score runaway and prove FIFO cache eviction under wraparound load. |

### Engineering Highlights
- **Bounded O(1) SHA-256 Deduplication (`_DedupeCache`, `_article_id`):** Computes deterministic 16-character SHA-256 digests over article URLs in a 10,000-entry FIFO buffer, avoiding regex URL-parsing vulnerabilities and unbounded memory growth.
- **Indian Equity Domain Lexicon (`sentiment_analyzer.py`, `sentitrade.py`):** Augments standard VADER compound scoring with NSE/BSE financial boosters (e.g., RBI rate actions, FII inflows, NPA, SEBI probes, breakouts), `×1.2` high-impact amplifiers, bounded `[-1.0, +1.0]` clipping, and 11-sector entity tagging.
- **ZeroMQ Signal Bus & Intelligence UI (`news_dashboard.py`):** Emits typed `SentimentSignal` events (`score`, `label`, `confidence`, `sectors`, `impact`) over ZeroMQ `PUSH` sockets and serves a dark-theme Plotly Dash analytics UI.

---

## Program Structure

```text
SentiTrade/
├── sentitrade.py             # SentiPipeline, FeedConfig, SentimentSignal, SHA-256 FIFO & ZMQ PUSH (528 lines)
├── sentiment_analyzer.py     # IndianMarketSentimentAnalyzer, sector keywords & lexicon boosters (206 lines)
├── news_dashboard.py         # Plotly Dash UI (/intel/) + Indian/global RSS, FII/DII & macro calendar (701 lines)
├── test_sentitrade.py        # 17 pytest specs: sentiment bounds, sector tagging, FIFO eviction, ZMQ callbacks (109 lines)
├── requirements.txt          # vaderSentiment, feedparser, pyzmq, dash, plotly, pytz, requests
└── docs/
    ├── assets/               # Animated 3D isometric SVGs (sentitrade-3d-hero.svg, nlp-architecture-3d.svg, lexicon-dedup-matrix-3d.svg)
    └── screenshots/          # Live Playwright capture of Plotly Dash UI (01_sentiment_dashboard.png)
```

---

## Quick Start & Testing

```bash
pip install -r requirements.txt
pytest test_sentitrade.py -v    # 17 / 17 passing (with vaderSentiment installed)
python sentitrade.py --port 28090
```
