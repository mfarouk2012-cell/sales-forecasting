# Sales Forecasting | Weekly Retail Sales

[Read the executed notebook](Sales_Forecasting.ipynb) · [Run on Kaggle](https://www.kaggle.com/code/mohamed1970/sales-forecasting-weekly-retail-sales) · [Mohamed Farouk](https://mfarouk2012-cell.github.io/#forecasting)

Every Sunday, a planner needs an estimate for the next seven days. Should the store repeat last week's sales or average several weeks? A four-week average reduced mean absolute error by **16.8%** against repeating the previous week, but it underestimated several peaks.

## Twelve weekly forecasts

| Method | Mean absolute error | WAPE | Mean forecast minus actual |
|---|---:|---:|---:|
| Last week | £60,982 | 21.25% | −£10,200 |
| Four-week mean | £50,766 | 17.69% | −£32,754 |
| Exponential smoothing | £52,259 | 18.21% | −£30,431 |

The first 20 complete weeks establish history. The next 20 select the method by mean absolute error. The last 12 evaluate that choice through 4 December 2011. Each forecast uses only earlier observations. Previous projects explored this retailer's autumn sales, so this is a retrospective comparison.

## Where planning gets harder

Recorded sales fell inside the historical error range in eight weeks. In each of the four remaining weeks, sales exceeded the upper bound. For the week ending 25 September, the £149,085 gap split into £71,167 from extra orders and £77,918 from larger average baskets.

Use the four-week mean as a starting point and check scheduled orders and promotions before planning capacity. A single year cannot establish annual seasonality. The target is gross merchandise value in GBP, excluding credits.

## Reproduce the analysis

Install dependencies with `python -m pip install jupyterlab pandas numpy matplotlib openpyxl`. Run the notebook in order. For offline use, place [online+retail.zip](https://archive.ics.uci.edu/static/public/352/online+retail.zip) in the working directory.

Chen, D. (2015). [Online Retail](https://doi.org/10.24432/C5BW33). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This analysis filters and aggregates the original invoices.
