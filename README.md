# Bitcoin Dataset Pipeline: Hybrid NLP & Technical Analysis

## Project Overview

A data processing framework designed for accessible financial modeling on limited hardware. This project bridges quantitative finance and Natural Language Processing (NLP) by leveraging lightweight, open-source LLMs that fit within a free Google Colab instance. It generates machine-learning-ready datasets for Bitcoin prediction by combining traditional technical analysis with semantic news understanding, all without requiring external API subscriptions.

### Pipeline Logic
1. **Time-Series Processing:** Calculates rolling volatility, momentum, and trend indicators from raw OHLCV data.
2. **NLP & Generative AI:** Summarizes news articles and extracts key market actors using LLMs.
3. **Semantic Analysis:** Converts key market actors into embeddings and sentiment scores using specialized Transformers.
4. **Data Fusion:** Aligns news and price data by date to create the final training set.

## Models & Tech Stack

This project relies on open-source models from the Hugging Face Hub:

* **Summarization & Entity Extraction:** [Qwen/Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct). These instruction-tuned LLMs provide reasoning capabilities for extracting specific entities (e.g., "SEC", "Binance").
* **Financial Sentiment:** [FinBERT (yiyanghkust/finbert-tone)](https://huggingface.co/yiyanghkust/finbert-tone). A BERT-based Transformer specifically pre-trained on financial text to detect market sentiment (Positive, Neutral, Negative).
* **Semantic Embedding:** [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2). A Sentence Transformer used to capture the semantic meaning of extracted entities.

## Data Sources

* **News Data:** Utilizes the [Bitcoin News Dataset](https://huggingface.co/datasets/edaschau/bitcoin_news) provided by `edaschau` on Hugging Face.
* **Financial Data:** Accepts standard OHLCV (Open, High, Low, Close, Volume) CSV data.

## Future Improvements

* **Batch Processing:** Currently, the pipeline iterates row-by-row. Implementing `batch_encode` and processing summarization in chunks would significantly speed up dataset generation.
* **Machine Learning Implementation:** Feeding the generated dataset into an XGBoost model to test predictive accuracy.
* **Data Augmentation:** Integrating on-chain metrics (hash rate, active addresses) to complement the News and Price data.
* **LLMFE:** Implement dataset with LLMFE. 
* **LLM API:** Evaluate performance with a payed API.
---

**Note:** *This notebook is optimized to run in Google Colab using a GPU runtime.*
**Disclaimer:** *This project is for educational and research purposes only and does not constitute financial advice.*