# Bitcoin Market Sentiment Analysis

## Overview
This repository contains a data‑science project that explores the relationship between Bitcoin market sentiment and trader performance. It includes exploratory data analysis, statistical testing, and visualizations to uncover insights from historical price and sentiment data.

## Features
- Data ingestion and preprocessing scripts
- Sentiment scoring using natural‑language processing techniques
- Statistical tests to evaluate sentiment impact on price movements
- Interactive visualizations built with Matplotlib/Seaborn

## Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/bitcoin-market-sentiment-analysis.git
cd bitcoin-market-sentiment-analysis

# Create a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`

# Install required packages
pip install -r requirements.txt
```

## Usage
Run the main analysis notebook:
```bash
jupyter notebook notebooks/analysis.ipynb
```
Or execute the provided scripts directly:
```bash
python src/data_preprocess.py
python src/sentiment_analysis.py
```

## Contributing
Feel free to open issues or submit pull requests. Please keep the coding style consistent and add tests for new functionality.

## License
This project is licensed under the MIT License – see the `LICENSE` file for details.
