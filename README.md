# youtube link - https://youtu.be/j_sKTZIl8Jc <br>
# (This youtube Video was made by me for explaining the project)

# COVID-19 World Data Analysis and Visualization

A comprehensive data analysis project using global COVID-19 data to explore regional distributions, key metrics (Confirmed, Deaths, Recovered), and a multi-criteria country ranking based on health outcomes.

-----

## 📊 Project Overview

This project provides an in-depth exploratory data analysis (EDA) of a snapshot of country-wise COVID-19 data. The goal is to visually represent the spread, lethality, and recovery rates across different **WHO Regions** and identify countries with the highest overall impact based on a custom scoring model.

-----

## 💾 Dataset

The analysis is based on the `country_wise_latest.csv` file.

**Key Columns:**

| Column Name | Description |
| :--- | :--- |
| `Country/Region` | Name of the country or region. |
| `Confirmed`, `Deaths`, `Recovered`, `Active` | Total figures as of the dataset date. |
| `New cases`, `New deaths`, `New recovered` | Changes in the last 24 hours (or most recent reporting period). |
| `Deaths / 100 Cases` | Case Fatality Ratio (CFR). |
| `Recovered / 100 Cases` | Recovery rate. |
| `1 week % increase` | Percentage growth of confirmed cases over the last week. |
| `WHO Region` | World Health Organization regional grouping. |

-----

## 🔎 Analysis and Findings

The analysis was performed using the `creating_plots.ipynb` Jupyter Notebook.

### 1\. Total Deaths Ranking (Top 10)

A bar chart was used to highlight the countries with the highest total reported deaths, showing the massive difference in impact across the globe.

| Country/Region | Total Deaths |
| :--- | :--- |
| **US** | **148,011** |
| **Brazil** | **87,618** |
| United Kingdom | 45,844 |
| Mexico | 44,022 |
| Italy | 35,112 |
| India | 33,408 |
| France | 30,212 |
| Spain | 28,432 |
| Peru | 18,418 |
| Iran | 15,912 |

### 2\. Death Rate by WHO Region

This analysis focuses on the lethality of the virus per region by calculating the overall Death Rate (`Total Deaths / Total Confirmed Cases * 100`).

| WHO Region | Death Rate (%) | **Insight** |
| :--- | :--- | :--- |
| **Europe** | **6.4%** | Highest observed case fatality rate. |
| Americas | 3.9% | |
| Western Pacific | 2.8% | |
| Eastern Mediterranean | 2.6% | |
| South-East Asia | 2.3% | |
| **Africa** | **1.7%** | Lowest observed case fatality rate. |

### 3\. Weekly Confirmed Cases by WHO Region

To identify regions that were seeing the fastest absolute growth in the preceding week, the `Confirmed last week` column was analyzed.

| WHO Region | Confirmed Cases Last Week |
| :--- | :--- |
| **Americas** | **7,815,198** |
| **Europe** | **3,146,816** |
| South-East Asia | 1,478,283 |
| Eastern Mediterranean | 1,398,847 |
| Africa | 608,120 |
| Western Pacific | 266,359 |

### 4\. Multi-Criteria "Best" Country Ranking

A custom score was created by ranking all 187 countries against **13 separate criteria** (e.g., low confirmed cases, low deaths, high recovered rate, low weekly percentage increase). The ranks were summed to produce a **Final Score**, where the lowest score is considered the "best" outcome.

| Country/Region | Final Score | Confirmed Cases | Deaths | Recovered / 100 Cases |
| :--- | :--- | :--- | :--- | :--- |
| **Holy See** | **450** | 12 | 0 | 100.00 |
| **Dominica** | **453** | 18 | 0 | 100.00 |
| **Grenada** | **455** | 23 | 0 | 100.00 |
| Saint Kitts and Nevis | 500 | 17 | 0 | 88.24 |
| Laos | 547 | 20 | 0 | 95.00 |

  * The top 15 "best" countries were primarily concentrated in the **Americas** (5 countries) and the **Western Pacific** (5 countries), followed by **Europe** (4 countries).

-----

## 💻 Technology & Requirements

  * **Python 3.x**
  * **Pandas:** For data manipulation and basic plotting.
  * **NumPy:** Used for advanced calculations.
  * **Matplotlib:** For plot customization and rendering.
  * **Seaborn:** For generating aesthetically pleasing statistical visualizations.

### How to Run

1.  Clone this repository:
    ```bash
    git clone [your-repo-link]
    ```
2.  Install the required Python libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn
    ```
3.  Open the Jupyter Notebook to view and run the analysis:
    ```bash
    jupyter notebook DATA VISUALIZATION PRACTICE/creating_plots.ipynb
    ```

    *(Note: The data file `country_wise_latest.csv` must be in the correct relative path as shown in the notebook for the code to run correctly.)*
