# U.S. Census API Analysis — CIS 3120 Final Project

A Python-based data analysis project that uses the **U.S. Census Bureau API** to explore income, population, education, and unemployment trends across all U.S. states.

---

## Project Overview

This project was completed as part of **CIS 3120 – Programming for Business Analytics** at Baruch College (CUNY), Zicklin School of Business.

We pulled real government data directly from the Census API, cleaned and transformed it using Pandas, and built visualizations to answer five business-relevant questions about the economic and demographic landscape of the United States.

**Team:** Elias Brouk, Kamronbek Ortikov, Jatin Talwar  
**Professor:** Javaly  
**Dataset:** U.S. Census Bureau — ACS 1-Year Data Profile (2021–2022)

---

## Research Questions

1. Which U.S. states have the highest median household income?
2. How does population size vary between different states?
3. Is there a relationship between education level and median household income?
4. Which states experienced the greatest population growth (2021–2022)?
5. Is there a relationship between unemployment rate and median household income?

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data cleaning, transformation, and analysis |
| Matplotlib | Data visualization (bar charts, scatter plots) |
| NumPy | Trend line calculation (linear regression) |
| Requests | API calls to the U.S. Census Bureau |
| Jupyter Notebook | Development and presentation environment |

---

## Dataset

Data was pulled live from the **U.S. Census Bureau ACS 1-Year Data Profile API**.

| Variable Code | Description |
|---|---|
| `DP03_0062E` | Median household income |
| `DP05_0001E` | Total population |
| `DP02_0068PE` | % of adults with a bachelor's degree or higher |
| `DP03_0005PE` | Unemployment rate |

- **Primary year:** 2022
- **Secondary year:** 2021 (used to calculate population growth)
- **Scope:** All 50 U.S. states + Washington D.C. (Puerto Rico excluded)

---

## Key Findings

- **Income:** Maryland ranked among the top states for median household income
- **Population:** California had the largest population; Wyoming the smallest — a difference of tens of millions of people
- **Education vs. Income:** Strong positive correlation (~0.7+) — states with higher bachelor's degree rates consistently show higher median incomes
- **Population Growth:** Southern and Mountain West states (e.g., Florida, Montana) led in growth from 2021 to 2022
- **Unemployment vs. Income:** Negative correlation — states with higher unemployment tend to have lower median household incomes

---

## How to Run

### 1. Clone or download this repository

```bash
git clone https://github.com/your-username/census-api-analysis.git
cd census-api-analysis
```

### 2. Install dependencies

```bash
pip install pandas matplotlib numpy requests jupyter
```

### 3. Launch the notebook

```bash
jupyter notebook CIS_3120_Census_Project_Notebook_Final.ipynb
```

> **Note:** The notebook fetches live data from the Census API — no local dataset file needed. An internet connection is required to run it.

### 4. (Optional) Access the cleaned dataset

After running the notebook, a file called `cleaned_census_project_data.csv` will be saved in the same directory for offline review.

---

## Project Structure

```
census-api-analysis/
│
├── CIS_3120_Census_Project_Notebook_Final.ipynb   # Main analysis notebook
├── cleaned_census_project_data.csv                # Output: cleaned dataset (generated on run)
└── README.md                                      # This file
```

---

## References

- [U.S. Census Bureau API Documentation](https://www.census.gov/data/developers/data-sets.html)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
- [Pandas `.corr()` Reference](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html)
- CIS 3120 course notes and examples
