# FLO Kazakhstan Product Price Analysis

## Question

How do sale prices compare with original prices across FLO Kazakhstan’s catalog, and how accurately can a linear model estimate the listed price?

## Data

The data was collected from [FLO Kazakhstan](https://flo.com.kz/) using Python requests and BeautifulSoup. Each row is one footwear listing. The [raw CSV](techical%20part.zip/FLO(products).csv) contains 10,000 listings and 10 fields. The [cleaned CSV](techical%20part.zip/Flo(products)_cleaned.csv) contains 6,338 items and 26 fields, including engineered variables. The repository folder named `techical part.zip` is a directory, not a ZIP archive.

## Method

The [notebook](techical%20part.zip/Bekbatyr_Yerkebulan_HW1.ipynb) scrapes listings, parses prices in Kazakhstani tenge (KZT), cleans missing values and repeated rows, explores prices and discounts, and fits ordinary least squares linear regression. This model provides an interpretable benchmark for how original price, discount, brand and material relate to the final listed price. The derived savings variable equals original price minus final price, so it must be excluded from prediction to avoid revealing the answer.

## Main result

The report gives a held-out R² of 0.9357 and mean absolute error of 2,224 KZT across 1,268 test items. Original price and discount are closely related to the final listed price, while brand and material add context. This is an estimate of the displayed price, not proof that a discount represents a bargain.

**Key plot:** Figure 1 in the [illustrated report](report.pdf) shows the selling-price distribution. Most items lie between 5,000 and 30,000 KZT. The report gives a median of 13,990 KZT and a mean of 17,421 KZT, reflecting the tail of higher-priced items.

## What I learned

I learned that a derived feature can leak the target value into a model. I also learned to interpret average prediction error in KZT alongside R² and to examine expensive items separately when errors vary with price.

## Files and reproduction

- [Notebook](techical%20part.zip/Bekbatyr_Yerkebulan_HW1.ipynb)
- [Raw data](techical%20part.zip/FLO(products).csv)
- [Cleaned data](techical%20part.zip/Flo(products)_cleaned.csv)
- [Report with charts](report.pdf)

Install JupyterLab, pandas, NumPy, requests, BeautifulSoup4, Matplotlib, seaborn, scikit-learn and statsmodels. Open a terminal **inside the `techical part.zip` directory**, where the notebook and both CSVs already have the filenames it expects. Run `jupyter lab`, then open the notebook. For the saved dataset, start at its EDA section and run the later cells in order. Running from the beginning collects live listings, requires internet access and can produce different catalog counts.

**Author:** Bekbatyr Yerkebulan
