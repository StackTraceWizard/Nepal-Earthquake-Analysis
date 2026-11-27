# Nepal Earthquake Analysis

An exploratory data analysis project on earthquake records in Nepal, accompanied by a Power BI dashboard.

## Dataset

The dataset was obtained from Kaggle:

[Nepal Earthquake Seismicity Dataset (1990–2026)](https://www.kaggle.com/datasets/amansinghnp/nepal-earthquake-seismicity-dataset-1990-2026)

The supplied CSV files contain earthquake records dated from **January 9, 1990 to December 7, 2025**.

## Repository Structure

```text
Nepal-Earthquake-Analysis/
├── data/
│   ├── raw/
│   │   └── nepal_earthquakes_1990_2025.csv
│   └── processed/
│       └── earthquake_analysis.csv
├── notebooks/
│   └── earthquake_analysis.ipynb
├── dashboard/
│   └── Nepal.pbix
├── README.md
├── requirements.txt
└── .gitignore
```

## Project Files

- `data/raw/` — Original earthquake dataset.
- `data/processed/` — Processed dataset used in the analysis.
- `notebooks/` — Jupyter Notebook containing the Python analysis.
- `dashboard/` — Power BI dashboard file.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI

## Getting Started

1. Clone or download this repository.
2. Install the Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `notebooks/earthquake_analysis.ipynb` in Jupyter Notebook or JupyterLab.

## Note

The original notebook and project data are included as supplied. The notebook's file path may need to be adjusted to your local folder location before running it.
