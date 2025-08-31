# Tesla Stock Price Forecasting using LSTM

## 1. 📌 Project Overview

This project implements a Long Short-Term Memory (LSTM) neural network to forecast Tesla stock prices based on historical data. The goal is to leverage time-series modeling techniques to predict future stock trends and evaluate the performance of deep learning models in financial forecasting.

---

## 2. 📂 Dataset

- **Source:** Yahoo Finance (fetched via yfinance library)
- **Ticker Used:** TSLA (Tesla Inc.)
- **Features Used:**
  - Closing prices
  - (Optional: Open, High, Low, and Volume for analysis)
- **Period:** Adjustable via yfinance API

---

## 3. 🛠️ Data Preprocessing

1. Downloaded historical stock price data.
2. Checked and handled missing values.
3. Applied `MinMaxScaler` to scale closing prices between 0 and 1.
4. Created time-series sequences (e.g., 60 timesteps as input → next day as output).
5. Split into 80% training and 20% testing datasets.

---

## 4. 🧠 LSTM Model Architecture

- **Input Layer:** Time-series sequences of stock prices
- **LSTM Layers:** One or more stacked LSTM layers with dropout regularization
- **Dense Layer:** Fully connected layer for final prediction
- **Loss Function:** Mean Squared Error (MSE)
- **Optimizer:** Adam
- **Metrics:** RMSE, MAE

---

## 5. ▶️ How to Run the Project

1. **Clone the repository:**

   ```sh
   git clone https://github.com/your-username/tesla-lstm-stock-prediction.git
   cd tesla-lstm-stock-prediction
   ```

2. **Create and activate a virtual environment (recommended):**

   - macOS/Linux:
     ```sh
     python -m venv venv
     source venv/bin/activate
     ```
   - Windows PowerShell:
     ```sh
     python -m venv venv
     venv\Scripts\activate
     ```

3. **Install dependencies:**

   ```sh
   pip install -r requirements.txt
   ```

4. **Run the script:**

   ```sh
   python tesla_lstm.py
   ```

5. **(Optional) Open the notebook:**
   ```sh
   jupyter notebook original_notebook.ipynb
   ```

---

## 6. 📊 Model Evaluation

- **Metrics Used:**
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - Mean Squared Error (MSE)
- **Visualization:**
  - Actual vs Predicted stock prices plotted using Matplotlib
  - Helps assess how closely predictions follow real market movements

---

## 7. 📈 Results & Insights

- The LSTM model captures the trend of Tesla’s stock prices reasonably well.
- Predictions follow the actual values but may lag during sharp spikes/drops.

**Key challenges:**

- Stock markets are influenced by external factors (news, events, policies) not captured in historical prices alone.

**Potential improvements:**

- Adding technical indicators (e.g., Moving Averages, RSI, MACD)
- Using hybrid models (LSTM + XGBoost)
- Applying walk-forward validation for more robust testing

---

## 8. 📷 Sample Output

- Predicted vs. Actual Tesla stock prices graph

---

## 9. 🚀 Future Work

- Deploy the model with Flask or Streamlit for real-time predictions
- Enhance with sentiment analysis on financial news and tweets
- Try Transformer-based models for improved accuracy

---

## 10. 📜 Requirements

- **Python:** 3.8+
- **Libraries:**
  - numpy
  - pandas
  - matplotlib
  - scikit-learn
  - tensorflow
  - keras
  - yfinance
  - jupyter

Install all with:

```sh
pip install -r requirements.txt
```

---

## 11. 👨‍💻 Author
