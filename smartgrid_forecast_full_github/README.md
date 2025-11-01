# Smart Grid AI Forecasting ⚡

AI-powered LSTM model predicting hourly energy demand from weather and load data.
Includes baselines, extreme-weather stress tests, and a Streamlit dashboard.

## Quickstart

```bash
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m src.data_io --config config.yaml
python -m src.features --config config.yaml
python -m src.baselines --config config.yaml
python -m src.train_lstm --config config.yaml
python -m src.stress_test --config config.yaml
python -m src.evaluate --config config.yaml
# Optional UI:
streamlit run src/app_streamlit.py
```

## Project Impact

This project demonstrates how AI can enhance smart grid resilience during extreme
weather events, aligning with sustainable energy infrastructure research goals.

---
Built by Johan Krishnan — high school researcher passionate about
AI, sustainability, and engineering for energy equity.
