# FTX Collapse: Reddit Sentiment & Network Analysis

This project analyzes the evolution of user perception and community structure within the r/CryptoCurrency subreddit before, during, and after the collapse of the FTX exchange in 2022.

Using **Social Network Analysis (SNA)** and **Natural Language Processing (NLP)**, we explored how a financial crisis impacts online social dynamics, shifting from isolated "bubbles" to a consolidated network of shared panic and support.

## Key Findings
* **Community Consolidation:** A topology analysis revealed a "phase transition" during the crisis. The number of distinct communities dropped (46 → 34), and network modularity decreased (0.338), indicating that users broke out of their usual bubbles to interact globally.
* **Sentiment Shift:** As expected, sentiment plunged, but the vocabulary analysis showed a shift from technical trading terms to fraud-related lexicon.

## 🛠️ Technologies & Libraries
* **Python 3.x**
* **Data Mining:** `PRAW` (Reddit API)
* **Network Analysis:** `NetworkX` (Graph construction, Louvain Modularity, Community Detection)
* **NLP:** `NLTK`, `VADER`, `Afinn` (Sentiment Analysis, Tokenization)
* **Data Processing:** `Pandas`, `NumPy`
* **Visualization:** `Matplotlib`, `Seaborn`, `WordCloud`

## 📂 Project Structure
* `FTX_Reddit_Sentiment_Network_Analysis.ipynb`: The main Jupyter Notebook containing data collection, processing, and analysis pipelines.
* `ReportWebSMA.pdf`: A summary presentation of the methodology and results.