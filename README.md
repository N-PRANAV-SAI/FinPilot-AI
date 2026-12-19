# FinPilot-AI

![CI](https://github.com/N-PRANAV-SAI/FinPilot-AI/actions/workflows/ci.yml/badge.svg)

Financial research and simulated paper-trading terminal combining technical indicators, news sentiment, fat-tailed risk calibration, and SEC 10-K retrieval.

## Live Demo
- App: https://finpliot-ai.streamlit.app/ (Streamlit free tier, first load may take ~30s if asleep)
- Walkthrough video: https://youtu.be/j7QxwJFl6J4?si=IfaHweMUP--ioojG

## Screenshots

| Terminal Home | Profit Predictor | Risk Analytics |
|---|---|---|
| ![FinPilot Home](assets/screenshots/home.png) | ![FinPilot Workflow](assets/screenshots/demo-workflow.png) | ![FinPilot Results](assets/screenshots/results.png) |

## Results

| Metric | Value | Sample Size / Setup | Caveat |
|---|---|---|---|
| `NVDA_QUANT` → `NVDA_HYBRID` ROC-AUC | `0.685 → 0.712` (`+0.027`) | 5-year daily OHLCV, single chronological `65/15/20` held-out split (`MODEL_CARD.md`) | NVDA-only on one split; lift may be within noise, no CI or multi-ticker significance check yet |
| `NVDA_HYBRID` Accuracy / F1 | `65.4%` / `0.697` | Same held-out split (16 technical + 3 FinBERT features) | Simulated research metric, not live trading performance |
| `AAPL_QUANT` → `AAPL_HYBRID` ROC-AUC | `0.665 → 0.694` (`+0.029`) | Single chronological held-out split (`MODEL_CARD.md`) | No confidence interval or walk-forward live test yet |
| Automated tests | `44` pytest passed | Local test suite (`FinPilot-AI/tests/`) | Some tests rely on mocked/cached market data |

## Architecture
- Streamlit terminal (and FastAPI backend) pulls daily OHLCV data, news headlines, and SEC EDGAR 10-K filings.
- `ReturnForecastingEngine` combines Random Forest and Ridge regressors with Student-t residual calibration; `ProsusAI/finbert` adds news sentiment.
- SQLAlchemy 2.0 ORM stores relational paper-trading state; embedded ChromaDB indexes 1,000-character SEC 10-K chunks for RAG.
- Diagram: [docs/architecture.md](docs/architecture.md)

## Run Locally
```powershell
pip install -r requirements.txt
streamlit run streamlit_app.py
pytest -q FinPilot-AI/tests
```

## Limitations & Known Issues
- **Simulated paper trading only:** Zero real-money connectivity; backtests enforce next-bar open execution and deduct round-trip costs/slippage, but do not guarantee real-world returns.
- **Single-split evaluation:** `NVDA` (`+0.027` AUC) and `AAPL` (`+0.029` AUC) results come from a single chronological split without confidence intervals or multi-ticker hypothesis testing.
- **API rate limits:** External market/news APIs can rate-limit during live calls; cached/fallback data keeps the UI responsive.
- **Metric doc note:** Earlier summaries mentioned `MSFT` (`0.658 → 0.682`), which is not present in `MODEL_CARD.md` and was omitted from the table above until verified.
