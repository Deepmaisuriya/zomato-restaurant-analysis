# Zomato Restaurant Analysis (Bangalore)

Exploratory data analysis of Zomato restaurant listings in Bangalore using Python, Pandas and Matplotlib.

## Questions
- Which locations have the most restaurants?
- How are ratings distributed?
- Is cost related to rating?
- Which cuisines are most common?
- Do restaurants with online ordering have higher ratings?

## Data
The raw file has 51,717 rows and 17 columns. The same restaurant appears in several listings, so I kept one row per name and address, which gives 12,499 restaurants. The dataset is not included in this repository because of its size.

## Cleaning
- Converted ratings such as `4.1/5` to numbers
- Treated `NEW` and `-` as missing instead of zero
- Removed commas from cost values

## Key findings
- Whitefield has the most restaurants (885), followed by Electronic City (730) and BTM (728).
- The median rating is 3.7. 3,183 restaurants have no rating.
- Cost and rating have a weak positive correlation (about 0.33).
- North Indian is the most common cuisine (5,035 restaurants).
- Online ordering shows little difference in average rating (3.65 vs 3.59).

## Charts
![Top locations](charts/top_locations.png)
![Rating distribution](charts/rating_distribution.png)
![Cost vs rating](charts/cost_vs_rating.png)
![Top cuisines](charts/top_cuisines.png)
![Online order and rating](charts/online_order_rating.png)

## How to run
1. Run `pip install -r requirements.txt`
2. Place `zomato.csv` inside a `data/` folder
3. Run `01_data_cleaning.ipynb`, then `02_eda.ipynb` from the `notebooks/` folder