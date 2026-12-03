# Dataset

This project uses the **Zomato Bangalore Restaurants** dataset.

## Download

Download the original dataset from Kaggle:

**[Zomato Bangalore Restaurants – Kaggle](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants)**

- **Dataset uploader:** Himanshu Poddar
- **Dataset size:** 51,717 rows and 17 columns
- **File used by this notebook:** `zomato.csv`

The dataset contains restaurant listing information such as restaurant name, location, cuisines, ratings, votes, online-order availability, table-booking availability, and approximate cost for two people.

## Setup

1. Open the Kaggle link above and download the dataset.
2. Extract the downloaded archive if it is compressed.
3. Locate the file named `zomato.csv`.
4. Place `zomato.csv` in the same folder as `Zomatooo.ipynb`.

The notebook loads the file using:

```python
df = pd.read_csv("zomato.csv", encoding="latin-1")
```

## Why isn't the dataset included here?

The raw CSV is too large to include in this GitHub repository under GitHub's recommended file-size limits. Keeping the dataset outside the repository makes the project easier to clone while still allowing others to download the data separately.

## Attribution and usage

The dataset is hosted on Kaggle and is attributed to its uploader, Himanshu Poddar. Please review the dataset page and its applicable terms/licensing before reusing or redistributing the data. This repository links to the dataset; it does not claim ownership of the underlying data.

---

**Note:** This project is an exploratory analysis of the dataset. The data represents restaurant listings from Bengaluru (Bangalore), not live or current Zomato information.
