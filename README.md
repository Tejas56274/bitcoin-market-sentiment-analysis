# bitcoin-market-sentiment-analysis

Data Science project analyzing Bitcoin market sentiment and trader performance using exploratory data analysis, statistical testing, and visualization.

## Overview

This repository contains a collection of Jupyter notebooks and Python scripts that:
- Load and preprocess Bitcoin price and sentiment data.
- Perform exploratory data analysis (EDA) to uncover patterns.
- Apply statistical tests to evaluate relationships between sentiment and market movements.
- Visualize results with plots and interactive charts.

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/bitcoin-market-sentiment-analysis.git
   cd bitcoin-market-sentiment-analysis
   ```
2. **Create a virtual environment** (optional but recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows use `venv\Scripts\activate`
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   *Note: The project uses only standard data‑science libraries (pandas, numpy, matplotlib, seaborn, scipy, etc.).*

## Usage

Open the Jupyter notebooks in the `notebooks/` directory to explore the analysis step‑by‑step:
```bash
jupyter notebook
```

Key notebooks include:
- `01_data_loading.ipynb` – Load raw CSV files and perform initial cleaning.
- `02_eda.ipynb` – Visualize price trends and sentiment distributions.
- `03_statistical_testing.ipynb` – Conduct correlation and hypothesis tests.
- `04_visualization.ipynb` – Generate final figures for reports.

You can also run the scripts directly if you prefer a command‑line workflow:
```bash
python scripts/run_analysis.py
```

## Contributing

Contributions are welcome. Please follow these guidelines:
- Keep code style consistent (PEP 8).
- Add or update docstrings for new functions.
- Include tests for any new logic.
- Ensure notebooks are cleared of output before committing.

## License

This project is licensed under the MIT License – see the `LICENSE` file for details.
