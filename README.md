# Nepal Earthquake Analysis (1990–2025)

An exploratory data analysis and interactive Power BI dashboard project analyzing earthquake activity in Nepal and surrounding regions from 1990 to 2025.

The project uses Python for data cleaning, preprocessing and exploratory data analysis, followed by Power BI for interactive visualization of earthquake patterns and trends.

## Dashboard Preview

![Nepal Earthquake Analysis Dashboard](Images/dashboard-preview.png)

## Project Overview

This project explores earthquake records to understand patterns in earthquake frequency, magnitude, depth, severity and geographical distribution.

The dataset contains **1,536 earthquake records**. Python was used to process and analyze the data, while Power BI was used to build an interactive dashboard presenting the key findings.

## Tools & Technologies

- **Python:** Data analysis and preprocessing
- **Pandas:** Data manipulation and cleaning
- **NumPy:** Numerical operations
- **Matplotlib & Seaborn:** Exploratory data visualization
- **Power BI:** Interactive dashboard development

## Project Structure

```text
Nepal-Earthquake-Analysis/
│
├── data/
│   ├── raw/
│   │   └── nepal_earthquakes_1990_2026.csv
│   └── processed/
│       └── earthquake_analysis.csv
│
├── notebooks/
│   └── earthquake_analysis.ipynb
│
├── dashboard/
│   └── Nepal.pbix
│
├── Images/
│   └── dashboard-preview.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Analysis Performed

- Explored earthquake records using Python.
- Processed date and time information.
- Analyzed earthquake frequency across months and years.
- Examined magnitude distribution and severity categories.
- Investigated earthquake depth patterns.
- Explored geographical distribution and city-level patterns.
- Created visualizations to identify trends and patterns.

## Power BI Dashboard

The interactive dashboard presents the following insights:

| Dashboard Component | Description |
|---|---|
| Total Earthquakes | Total number of recorded earthquakes |
| Maximum Magnitude | Highest recorded earthquake magnitude |
| Average Magnitude | Average earthquake magnitude |
| Average Depth | Average earthquake depth in kilometres |
| Geographical Map | Spatial distribution of earthquake records |
| Monthly Analysis | Earthquake frequency across months |
| Yearly Analysis | Year-wise earthquake trends |
| Severity Distribution | Distribution across magnitude categories |
| City Comparison | Average depth and magnitude by city |

## Dataset

The project uses a Nepal earthquake dataset containing earthquake records and attributes such as date, time, location, magnitude and depth.

Both raw and processed datasets are included in the `data/` directory.

## How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/StackTraceWizard/Nepal-Earthquake-Analysis.git
```

**2. Navigate to the project directory**

```bash
cd Nepal-Earthquake-Analysis
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Run the Jupyter Notebook**

Open `notebooks/earthquake_analysis.ipynb` using Jupyter Notebook or JupyterLab.

**5. Explore the dashboard**

Open `dashboard/Nepal.pbix` using Microsoft Power BI Desktop.

## Key Highlights

- Analyzed 1,536 earthquake records.
- Performed data preprocessing and exploratory analysis using Python.
- Developed an interactive Power BI dashboard.
- Visualized temporal, geographical and magnitude-related earthquake patterns.

## Author

**StackTraceWizard**

GitHub: [StackTraceWizard](https://github.com/StackTraceWizard)
