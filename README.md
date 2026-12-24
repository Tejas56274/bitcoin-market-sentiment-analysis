# Bitcoin Market Sentiment Analysis

**Data Science project** that explores the relationship between Bitcoin market sentiment and trader performance using exploratory data analysis, statistical testing, and visualisation.

---

## Table of Contents
- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Data Sources](#data-sources)
- [Contributing](#contributing)
- [License](#license)

---

## Overview
This repository contains notebooks and scripts that:
1. Load and preprocess Bitcoin price and sentiment data.
2. Perform exploratory data analysis (EDA) to uncover patterns.
3. Apply statistical tests to evaluate the significance of observed relationships.
4. Visualise findings with plots and interactive charts.

The goal is to provide insights into how market sentiment may influence trader behaviour and price movements.

---

## Installation
```bash
# Clone the repository
git clone https://github.com/your-username/bitcoin-market-sentiment-analysis.git
cd bitcoin-market-sentiment-analysis

# Create a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`

# Install required packages
pip install -r requirements.txt
```

---

## Usage
Run the Jupyter notebooks in the `notebooks/` directory to reproduce the analysis:
```bash
jupyter notebook
```
Open the desired notebook (e.g., `01_data_preprocessing.ipynb`) and execute the cells sequentially.

For script‑based execution, see the `scripts/` folder for command‑line utilities.

---

## Project Structure
```
bitcoin-market-sentiment-analysis/
├─ data/            # Raw and processed datasets
├─ notebooks/      # Jupyter notebooks for analysis
├─ scripts/        # Helper scripts (e.g., data download, cleaning)
├─ README.md       # This file
└─ requirements.txt
```

---

## Data Sources
- **Bitcoin price data** – sourced from public APIs such as CoinGecko or Binance.
- **Sentiment data** – collected from Twitter, Reddit, or news APIs using keyword filters.

All data handling respects the respective terms of service.

---

## Contributing
Contributions are welcome! Please fork the repository, create a feature branch, and submit a pull request. Follow the existing code style and include tests for new functionality.

---

## License
This project is licensed under the MIT License – see the `LICENSE` file for details.
