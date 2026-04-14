# FinSentinel — Financial Risk Intelligence System

A multi-signal system that monitors how financial stress builds and spreads across major stocks using **news sentiment**, **network analysis**, and **time series forecasting**.

---

## 🚀 What It Does

* Scores **1.8 million financial news headlines** using **FinBERT**, a transformer model trained specifically on financial text
* Builds a **contagion network** showing how stocks are interconnected and ranks them by systemic importance
* Forecasts a **market-wide stress index** using an **LSTM neural network**
* Validates predictions against the **2020 COVID-19 market crash**
* Stores all processed data in a **relational SQL database** and enables risk analysis through SQL queries

---

## 🧱 Tech Stack

| Layer            | Tools / Libraries                            |
| ---------------- | -------------------------------------------- |
| NLP              | HuggingFace Transformers, FinBERT (ProsusAI) |
| Network Analysis | NetworkX, Plotly                             |
| Deep Learning    | PyTorch, LSTM                                |
| Data Processing  | pandas, NumPy, scikit-learn                  |
| Database         | SQLite, SQLAlchemy                           |
| Visualization    | Matplotlib, Seaborn, Plotly                  |

---

## 📊 Data

| Dataset                  | Source                                  | Rows |
| ------------------------ | --------------------------------------- | ---- |
| Financial News Headlines | Kaggle — massive-stock-news-analysis-db | 1.8M |
| S&P 500 Stock Prices     | Kaggle — sandp500                       | 619K |

**Instructions:**

* Download both datasets
* Place the CSV files in the same directory as the notebook before running

---

## ⚙️ How to Run

### 1. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn transformers torch tqdm networkx plotly scikit-learn sqlalchemy
```

### 2. Run the Notebook

* Open `FinSentinel.ipynb`
* Run all cells from top to bottom

**Note:**
FinBERT will download automatically on first run (~400MB).

---

## 📈 Stocks Covered

AAPL · AMZN · GOOGL · JNJ · JPM · META · MSFT · NVDA · PG · XOM

---

## 🔍 Key Findings

* **March 2020** appears among the most stressed periods in SQL-based analysis, aligning with the global COVID-19 market crash
* **Tech stocks** (AAPL, MSFT, GOOGL, META) form a tightly connected cluster in the contagion network, meaning stress propagates quickly between them
* The **LSTM-based stress index** rises ahead of the most severe market downturns, indicating predictive capability

---

## 🧠 System Architecture (Overview)

1. **Ingest Data** → Load news headlines and stock prices
2. **Sentiment Analysis** → Score headlines using FinBERT
3. **Network Construction** → Build stock correlation/contagion graph
4. **Time Series Modeling** → Train LSTM to predict stress index
5. **Storage Layer** → Save processed data in SQLite database
6. **Query Engine** → Perform financial risk analysis via SQL

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only**.
It does **not constitute financial advice** and should not be used for investment decisions.

---

## 🚀 Future Improvements

* Deploy as an interactive dashboard (Streamlit or Dash)
* Incorporate real-time news streaming APIs
* Expand stock coverage beyond S&P 500
* Experiment with transformer-based time series models
* Add anomaly detection for early crisis signals

---

## 👨‍💻 Author

**Esther Moemeke**
linkedin.com/in/moemekeesther

---
