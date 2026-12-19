# FinPilot-AI Architecture

```mermaid
flowchart LR
  DATA["Yahoo Finance OHLCV + News + SEC 10-K"] --> FE["16 Technical Features + ProsusAI/finbert"]
  FE --> MOD["RF + Ridge + Student-t Calibration"]
  MOD --> EVAL["Chronological 65/15/20 Split + VaR/CVaR + SHAP"]
  DATA --> RAG["Embedded ChromaDB (1000-char chunks)"]
  EVAL --> APP["Streamlit Terminal & FastAPI + SQLAlchemy 2.0"]
  RAG --> APP
```
