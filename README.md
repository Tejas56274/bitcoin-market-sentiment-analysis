# bitcoin-market-sentiment-analysis

Data Science project analyzing Bitcoin market sentiment and trader performance using exploratory data analysis, statistical testing, and visualization.

## Overview

This repository contains scripts and notebooks that:
- Load and preprocess Bitcoin market data.
- Perform sentiment analysis on related news and social media.
- Correlate sentiment scores with market movements.
- Visualize findings with plots and interactive dashboards.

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

> **Note**: The project relies only on standard data‑science libraries (pandas, numpy, matplotlib, seaborn, scikit‑learn, etc.). No additional system dependencies are required.

## Usage

Run the main analysis notebook:

```bash
jupyter notebook notebooks/analysis.ipynb
```

Or execute the provided scripts directly:

```bash
python src/load_data.py   # Load and clean raw data
python src/sentiment.py   # Perform sentiment scoring
python src/visualize.py   # Generate plots
```

## Contributing

Feel free to open issues or submit pull requests. Please keep the code style consistent (PEP 8) and add tests for new functionality.

---

*This README was updated to give a clearer picture of the project's purpose and how to get started.*