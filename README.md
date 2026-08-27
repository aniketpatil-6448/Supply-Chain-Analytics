# 📦 Supply-Chain-Analytics

An end-to-end data analysis project that explores a real-world supply chain dataset to uncover operational bottlenecks, identify high-risk products, and deliver actionable business recommendations — using Python, statistical analysis.

## 🎯 Overview

This project walks through a complete analytics workflow on supply chain data: from raw data ingestion and cleaning, through exploratory analysis and root cause investigation.

The goal is to demonstrate how data analysts translate a business problem — *"where are we losing efficiency in the supply chain, and which products are at risk?"* — into a structured analysis that stakeholders can act on.

## ❓ Business Problem

Supply chains generate large volumes of operational data (orders, shipments, inventory, fulfillment times) but that data is rarely used to its full potential. This project answers:

- Where are the bottlenecks in the supply chain, and what's causing them?
- Are there seasonal or time-based patterns in demand and fulfillment?
- Which products are at the highest risk of delay, shortage, or quality issues?
- What concrete actions can improve efficiency going forward?

## 🏗️ Workflow

```
Raw Data → Data Cleaning & Feature Engineering → Exploratory Data Analysis
        → Bottleneck Detection → Root Cause Analysis → Time Series Analysis
        → Business Insights & Recommendations
```

## ✨ Features

- **Data Cleaning & Feature Engineering** — handling missing values, correcting data types, and engineering features relevant to supply chain performance
- **Exploratory Data Analysis (EDA)** — statistical summaries and visualizations to understand distributions, relationships, and anomalies in the data
- **Bottleneck Detection** — identifying stages in the supply chain where delays or inefficiencies concentrate
- **Root Cause Analysis** — digging into *why* bottlenecks occur, not just where
- **Time Series Analysis** — examining demand and fulfillment trends over time
- **Business Insights & Recommendations** — translating analytical findings into a professional report with clear, actionable next steps

## 📦 Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

## 📁 Project Structure

```
supply-chain-analytics/
├── data/
│   └── supply_chain_data.csv        # Raw dataset
├── notebooks/
│   └── supply_chain_analysis.ipynb  # Main analysis notebook
├── requirements.txt                 # Project dependencies
└── README.md                        # This file
```

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- pip / virtualenv

### Installation

```bash
git clone https://github.com/<your-username>/supply-chain-analytics.git
cd supply-chain-analytics
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Running the Analysis

```bash
jupyter notebook notebooks/supply_chain_analysis.ipynb
```
## 📈 Results

- Identified key bottleneck stages contributing to fulfillment delays
- Surfaced the primary drivers behind those delays through root cause analysis
- Built a classification model to flag high-risk products ahead of time
- Compiled findings into a business-facing report with prioritized recommendations

## 📚 Dataset

Supply chain operations dataset covering orders, shipping, and product-level attributes used to analyze fulfillment performance and risk.

## 🙋 Author

**Aniket Patil**
[GitHub](https://github.com/aniketpatil-6448) · [LinkedIn](https://linkedin.com/in/aniket-patil) · aniketpatil6448@gmail.com
