# Grocery demand forecasting and pricing

My first pricing project. I use real grocery data to find out how much sales change when the price changes, forecast next week's sales, and look for better prices.

Data: dunnhumby "Breakfast at the Frat", 156 weeks (January 2009 to January 2012), 77 US stores. I focus on cereal (15 products).

## Notebooks (run in this order)

1. `01_know_your_data.ipynb` - cleaning and EDA
2. `02_price_elasticity.ipynb` - regression with controls, elasticity per product
3. `03_demand_forecasting.ipynb` - simple methods vs machine learning
4. `04_price_optimization.ipynb` - best price, sensitivity, how to test it

## Main results

- A simple regression says elasticity is -0.5. After controlling for product, store and promotions it is about -1.7.
- Gradient boosting has 26% error (WAPE) for next week, the best simple method has 48.5%.
- Shelf tag discounts on Cheerios 12 oz cut the price by 21% but only bring about 10% more units.
- With assumed margins of 20-50%, a 5% higher price gives more profit for the 6 products with a stable elasticity. This should be tested in stores first.

## Limits

- there are no costs in the data, so all profit numbers use a guessed margin
- prices were not random, so the elasticity is not proof of cause and effect
- no competitor prices
- no row in the data when a product sold nothing in a week

## Setup

The data is not in this repo. Download "Breakfast at the Frat" from https://www.dunnhumby.com/source-files/ and put the Excel file here:

```
datasets/dunnhumby - Breakfast at the Frat.xlsx
```

Then:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Run the notebooks in order, each one uses files saved by the one before.
