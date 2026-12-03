# Zomato Restaurant Data Analysis

An Exploratory Data Analysis (EDA) project using Python to investigate restaurant data from Zomato. The notebook focuses on data inspection and cleaning, restaurant ratings, online ordering, table booking, customer votes, approximate cost, and location-level comparisons.

## Project Overview

This project explores a dataset containing **51,717 restaurant records and 17 columns**. The records describe restaurants in Bengaluru (Bangalore), including their locations, cuisines, restaurant types, ratings, customer votes, online-order availability, table-booking availability, and approximate cost for two people.

The goal is to practice the end-to-end EDA workflow and identify patterns in restaurant ratings and service features.

## Repository Contents

```text
Zomato-EDA/
├── Zomatooo.ipynb       # Jupyter notebook containing the analysis
├── zomato.csv           # Dataset used by the notebook (add this file)
├── README.md            # Project documentation
├── requirements.txt     # Python dependencies
└── .gitignore           # Files excluded from Git
```

> **Dataset note:** The notebook loads `zomato.csv` from the current working directory. Add the dataset to the repository (or update the notebook's path) before sharing the project. Check the dataset's license and source terms before redistributing it.

## Tools & Libraries

- **Python** — programming language
- **Pandas** — data loading, cleaning, grouping, aggregation, and tabular analysis
- **NumPy** — handling missing values and numerical operations
- **Matplotlib** — plotting
- **Seaborn** — statistical visualizations
- **Jupyter Notebook** — interactive analysis

## Dataset

The notebook initially inspects a dataset with the following fields:

| Field | Description |
|---|---|
| `url` | Zomato restaurant page |
| `address` | Restaurant address |
| `name` | Restaurant name |
| `online_order` | Whether online ordering is available |
| `book_table` | Whether table booking is available |
| `rate` | Restaurant rating |
| `votes` | Number of votes |
| `phone` | Restaurant contact number |
| `location` | Restaurant locality |
| `rest_type` | Restaurant type |
| `dish_liked` | Dishes liked by customers |
| `cuisines` | Cuisine categories |
| `approx_cost(for two people)` | Approximate cost for two people |
| `reviews_list` | Customer review data |
| `menu_item` | Menu item information |
| `listed_in(type)` | Listing category |
| `listed_in(city)` | City used in the listing |

## Analysis Workflow

### 1. Data inspection

The notebook uses methods such as `head()`, `tail()`, `sample()`, `info()`, `describe()`, `shape`, `columns`, and missing-value counts to understand the dataset.

### 2. Data cleaning and preparation

The notebook performs the following operations:

- Removes the `dish_liked` column, which has approximately **54.29% missing values** in the initial dataset.
- Removes the `phone` column.
- Cleans the `rate` field by removing `/5`, handling `NEW` and `-` entries as missing values, and converting ratings to numeric values.
- Removes commas from `approx_cost(for two people)` and converts the field to numeric.
- Fills missing `location`, `rest_type`, and `cuisines` values with their respective modes.
- Fills missing approximate-cost values with the median.
- Fills missing rating values with the median.
- Checks for duplicate rows.

### 3. Univariate analysis

The notebook examines individual variables using:

- Box plots
- Histograms
- KDE distribution plots
- Count plots

Examples include the distribution of restaurant ratings, approximate cost, and online-order availability.

### 4. Bivariate analysis

The notebook compares:

- Online ordering vs. restaurant rating
- Table booking vs. restaurant rating
- Customer votes vs. restaurant rating
- Approximate cost vs. restaurant rating

It uses box plots, scatter plots, group-by aggregations, and correlation calculations.

### 5. Multivariate analysis

The notebook includes:

- Correlation matrix and heatmap
- Pair plot
- Cross-tabulation of online ordering and table booking
- Pivot tables for location-wise rating comparisons
- Violin plot
- Strip plot

## Selected Findings From the Notebook

The following values are outputs recorded in the notebook:

| Analysis | Result |
|---|---:|
| Restaurant records | 51,717 |
| Initial dataset columns | 17 |
| Locations in the location-wise pivot table | 93 |
| Restaurants with online ordering | 58.87% |
| Restaurants without online ordering | 41.13% |
| Mean rating: online ordering available | 3.72 |
| Mean rating: online ordering unavailable | 3.67 |
| Mean rating: table booking available | 4.13 |
| Mean rating: table booking unavailable | 3.64 |
| Correlation: votes and rating | 0.427 |
| Correlation: approximate cost and rating | 0.365 |
| Correlation: votes and approximate cost | 0.381 |

### Initial observations

- Online ordering is marked as available for a larger share of records than unavailable.
- In this dataset, restaurants with table booking have a higher average rating than restaurants without table booking.
- Votes and ratings show a moderate positive correlation.
- Approximate cost and ratings also show a positive correlation.

These are descriptive associations in this dataset; they do **not** establish that online ordering, table booking, votes, or cost cause a change in restaurant ratings.

## Important Data-Cleaning Limitation

The notebook fills missing restaurant ratings with the median before performing the later rating analyses. This means the reported rating averages, distributions, and correlations are based partly on imputed values, not only on ratings originally supplied in the dataset.

For a more reliable analysis, consider retaining the original missing ratings and calculating rating-based statistics using only observed ratings. The current notebook is a learning/EDA exercise, and its findings should be interpreted with this limitation in mind.

## How to Run the Project

1. Clone or download this repository.
2. Make sure `Zomatooo.ipynb` and `zomato.csv` are in the same directory.
3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Zomatooo.ipynb` and run the cells.

The notebook currently reads the dataset with:

```python
df = pd.read_csv("zomato.csv", encoding="latin-1")
```

## Future Improvements

- Rework missing-rating handling so that missing ratings are not replaced before rating-based analysis.
- Compare restaurant ratings across locations, cuisines, and restaurant types.
- Explore the relationship between cost, votes, ratings, and service options in more detail.
- Add concise written interpretations below visualizations.
- Develop a final set of business insights and recommendations.

## Project Status

**Current stage:** Exploratory Data Analysis (EDA) — initial analysis completed; further cleaning, interpretation, and insight development planned.

---

*Created as a Python data analysis learning project.*
