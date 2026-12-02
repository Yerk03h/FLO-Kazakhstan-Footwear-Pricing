# FLO Kazakhstan Product Price Analysis

How do sale prices compare with original prices across FLO Kazakhstan’s catalog? This Python notebook explores prices and discounts in Kazakhstani tenge (KZT) and uses linear regression to predict a product’s listed price.

## Files

| File | Contents |
| --- | --- |
| `Bekbatyr_Yerkebulan_HW1(1).ipynb` | Web scraping, cleaning, exploratory analysis, and price modeling |
| `FLO(products)(1).csv` | 10,000 raw listings with 10 fields, including brand, price, discount, and material |
| `Flo(products)_cleaned(1).csv` | 6,338 records with 26 fields, including numeric prices, savings, price bands, and encoded categories |

## What the analysis shows

The notebook converts prices such as `22 990,00 KZT` to numeric values, checks for duplicates and missing values, and visualizes the relationship between original and current prices. It also examines a modeling pitfall: savings equals original price minus current price. Using savings together with original price would reveal the value the model is trying to predict.

## Run the notebook

1. Download the notebook and both CSVs into the same folder.
2. Remove the final `(1)` from each CSV filename so the notebook can find `FLO(products).csv` and `Flo(products)_cleaned.csv`. Keep the capitalization shown.
3. From that folder, install the dependencies and open JupyterLab.

   ```bash
   python -m pip install jupyterlab pandas numpy requests beautifulsoup4 matplotlib seaborn scikit-learn statsmodels
   jupyter lab
   ```

4. Open the notebook. To explore the saved data, start at **EDA** and run the remaining cells in order. To collect fresh listings and rebuild both CSVs, run the notebook from the beginning. The scraping step requires internet access and writes to the same CSV filenames.

**Author:** Bekbatyr Yerkebulan
