🧠 Crypto Trader Sentiment Analysis
📌 Project Architecture
<img src="assets/trader_sentiment_pipeline_architecture.jpg" height="300" width="1000" />

Google Colab Link:
https://colab.research.google.com/drive/1Yo8jBDMdxiAm1sGl8u6l6o1VP395A7XJ?usp=sharing
/content/drive/MyDrive/ds_Dayakar_sentiment/Internshala_assignment.ipynb

👋 Introduction
This repository contains an end-to-end quantitative research pipeline that evaluates cryptocurrency traders’ performance in relation to market sentiment.

The project covers data collection, feature engineering, statistical analysis, clustering, predictive modeling, and causality testing — all in a single automated workflow.

It’s designed for quant analysts, data scientists, and crypto researchers who want to measure and understand how sentiment impacts trading outcomes.

📝 Project Description
The main objective is to:

Load trade-level data from a CSV file.

Build and enrich market-level features.

Optionally merge with an external sentiment index (e.g., Fear & Greed Index).

Compute trader performance metrics.

Analyze correlations and cross-correlations.

Cluster traders based on performance and behavior.

Train a predictive model to forecast future PnL.

Run Granger causality tests to check if sentiment changes precede trader performance shifts.

Export visual and tabular outputs.

The entire workflow is contained in a single script:
trader_sentiment_full_pipeline.py


💼 Requirements

| Library        | Description                             |
| -------------- | --------------------------------------- |
| `pandas`       | Data manipulation and analysis          |
| `numpy`        | Numerical computations                  |
| `matplotlib`   | Data visualization                      |
| `seaborn`      | Statistical visualizations              |
| `scikit-learn` | Machine learning models and clustering  |
| `statsmodels`  | Statistical tests and Granger causality |
| `scipy`        | Scientific computations                 |
| `pathlib`      | File and folder path handling           |
| `argparse`     | Command-line argument parsing           |
| `os`           | OS-level operations                     |
Install dependencies with:
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy
🚀 Getting Started
🔗 Cloning the Repository

git clone <your_repo_url>
cd <your_repo_folder>


🖥️ Working with the Code
Once cloned, follow these steps:

STEP - 1️⃣ : Place your data files
Trade history CSV — e.g., historical_data.csv

Required columns: account, coin, price, trade size, side, timestamp, closed_pnl, fees

Optional sentiment CSV — e.g., fear_greed_index.csv

Required columns: timestamp, sentiment score

STEP - 2️⃣ : Edit script paths
Open trader_sentiment_full_pipeline.py and set:

python
Copy code
TRADE_CSV = "path/to/historical_data.csv"
SENTIMENT_CSV = "path/to/fear_greed_index.csv"  # Leave empty if not using
OUTPUT_DIR = "output"


STEP - 3️⃣ : Run the pipeline
From terminal:

python trader_sentiment_full_pipeline.py

STEP - 4️⃣ : Review outputs
The script generates in OUTPUT_DIR:

trader_summary_metrics.csv — performance metrics per trader

trade_level_correlation_matrix.csv — correlation matrix

corr_matrix_trade_level.png — visual heatmap

rolling_corr_top_accounts1.png — rolling correlation chart

cluster_centers.csv — clustering results

feature_importances.csv — ML model feature rankings

granger_causality_pvalues.csv — causality results

textual_summary.txt — analysis summary

📖 User Guide
Example minimal run:
cd /path/to/repo
python trader_sentiment_full_pipeline.py

💡 Notes
Large datasets improve statistical validity.

Granger causality tests require stationary time series; preprocessing may be needed.

If no external sentiment is provided, the script generates a market-derived proxy.

🙌 Contributing
Pull requests are welcome on a separate branch.

🏁 Conclusion
This project demonstrates the ability to:

Integrate market and sentiment data.

Apply quantitative and machine learning techniques.

Produce actionable insights for trading analysis.

It can serve as a foundation for quant strategy research or trader behavior studies.

💡 Created by
👨‍💻 Dayakar Sura
📊 Data Science