# 📈 The Sentiment Hedge Fund: Tesla (TSLA) Market Mood Analysis

## 📌 Project Overview
A Financial Engineering tool that analyzes **Market Sentiment** in real-time. This project scrapes live news headlines for specific tickers (like TSLA) and uses **Financial BERT (NLP)** to determine if the market mood is Positive, Negative, or Neutral.

## 🚀 Key Features
* **Web Scraping:** Custom scraper built with `BeautifulSoup` to fetch live data from Finviz.
* **Financial NLP:** Utilizes `ProsusAI/finbert`, a BERT model fine-tuned specifically for financial language.
* **Data Visualization:** Interactive charts using `Plotly` to display sentiment distribution.

## 🛠️ Technologies Used
* **Python 3.11**
* **Hugging Face Transformers** (BERT models)
* **BeautifulSoup4** (Web Scraping)
* **Pandas** (Data Engineering)
* **Plotly** (Visualization)

## 📊 How to Run
1.  Clone the repository:
    ```bash
    git clone [https://github.com/Nielr2004/Sentiment-Hedge-Fund.git](https://github.com/Nielr2004/Sentiment-Hedge-Fund.git)
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Open `Sentiment_Hedge_Fund.ipynb` and run all cells.