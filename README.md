# CO2 Emission Forecasting: India to 2027

Predicts a country's yearly CO2 emissions from population, GDP and energy use, then forecasts **India's emissions up to 2027** under Low, Normal and High scenarios. Built as a college-industry machine learning project (Climate Studies domain).

**Tools:** Python, pandas, NumPy, scikit-learn, XGBoost, Matplotlib, Seaborn, Google Colab

---

## Problem
Emissions forecasts help plan energy and climate policy. The goal here is to predict yearly CO2 for each country using only socio-economic inputs, and to project India's emissions several years ahead, where future CO2 is not known.

## Dataset
- **Source:** Our World in Data (OWID) CO2 dataset, via Kaggle: https://www.kaggle.com/datasets/danielrpdias/co2-and-greenhouse-gas-emissions
- **Data dictionary:** OWID codebook, https://github.com/owid/co2-data
- **Size:** 25,204 rows x 58 columns (one row = one country in one year)
- Not included in this repo. Download `owid-co2-data.csv` and zip it as `owid-co2-data.csv.zip` (see "How to run").

## Approach
1. **Cleaning:** kept real countries only (group rows such as World or Africa would double-count), kept 1990-2020, and kept 9 relevant columns. 
2. **Missing values:** GDP is empty for 2019-2020, so the modelling data covers **1991-2018, 163 countries, 4,365 rows**.
3. **Avoiding data leakage:** columns calculated from CO2 (such as `co2_per_capita`, `cumulative_co2`) were **not** used as inputs. `coal_co2`, `oil_co2` and `gas_co2` were used only for a chart.
4. **Features:** `year`, `population`, `gdp`, `primary_energy_consumption`, plus engineered `gdp_per_capita` and `energy_per_capita`. A per-country `co2_last_year` lag feature was tested separately.
5. **Time-based split (no shuffling):** train 1991-2014 (3,881 rows), test 2015-2018 (484 rows).
6. **Models compared:** Naive baseline (next year = this year), Linear Regression, Random Forest and XGBoost, each with and without last year's CO2. Scored on train, 4-fold expanding-window cross-validation and the unseen test years. Models were not tuned (`n_estimators=200`, `random_state=42`, other settings default).

## Results: all countries (test 2015-2018)

| Model | Features | Test R² (%) | MAE (Mt) | RMSE (Mt) |
|---|---|---|---|---|
| Naive guess | last year only | 99.93 | 8.26 | 28.03 |
| **Linear Regression (final)** | **without last year** | **99.02** | **42.98** | **103.73** |
| Random Forest | without last year | 99.79 | 19.51 | 47.82 |
| XGBoost | without last year | 99.81 | 19.10 | 45.92 |
| Linear Regression | with last year | 99.91 | 9.13 | 31.95 |
| Random Forest | with last year | 99.86 | 11.44 | 39.36 |
| XGBoost | with last year | 99.91 | 10.38 | 31.56 |

R² is about 99% for almost every model because large emitters dominate it, so MAE and RMSE are more informative. Mt = million tonnes of CO2.

## Why Linear Regression was chosen as the final model
- Tree models (Random Forest, XGBoost) **cannot predict values larger than those seen in training**, while India's emissions keep growing past the training range.
- Without last year's CO2, a forecast needs only population, GDP and energy, so it can run **many years ahead** instead of one step at a time.
- It is simple and explainable.

**Trade-off:** across all countries, this model has the highest error of the group (MAE 43 Mt versus about 19 Mt for tree models), especially for tiny emitters. On **India**, the target of this project, it back-tests best.

## India back-test (2015-2018, average absolute error)

| Model | Error (%) |
|---|---|
| **Linear Regression (no last year)** | **2.8** |
| Naive (uses real last year) | 4.2 |
| XGBoost (with last year) | 7.2 |
| Random Forest (with last year) | 9.0 |
| XGBoost (no last year) | 9.2 |
| India-only straight-line trend | 13.9 |

## India forecast to 2027
Future inputs are projected using India's 5-year average growth: population 1.10%, GDP 6.93%, energy 5.01% per year. Scenarios change GDP and energy growth by -2% (Low), 0 (Normal) and +2% (High) per year.

| Year | Low (Mt) | Normal (Mt) | High (Mt) |
|---|---|---|---|
| 2019 | 2,517 | 2,550 | 2,584 |
| 2023 | 2,690 | 2,878 | 3,082 |
| 2027 | 2,863 | 3,243 | 3,685 |

- The Normal case grows about 3.1% per year.
- **Projection check:** pretending it was 2014 and projecting inputs for 2015-2018, the average error was 1.3%.
- **Reality check:** 2019 forecast was 2.9% below actual. 2020 forecast was 7.7% above actual because the COVID lockdown cut emissions, which no model like this predicts.

![India forecast](images/india_forecast.png)
![Actual vs predicted](images/actual_vs_predicted.png)

## Key takeaways
- A simple linear model with the right inputs forecast India within about 3% on unseen years.
- Energy use is the strongest input to the final model, followed by GDP and population (weights are indicative because the inputs overlap).
- Beating a naive "same as last year" baseline is hard for one-step predictions, so model choice should match the forecasting goal.

## Limitations
- Weak on small countries: the median country error is about 49%, and MAPE is 162% (a small absolute error on a small number looks large in percent).
- The forecast depends on the assumption that India keeps its recent growth rates.
- GDP data ends in 2018, so 2019-2020 are used only for comparison.
- Models were not tuned. Hyperparameter tuning is future work.

## How to run
1. Open `CO2_Forecast_India_FINAL.ipynb` in Google Colab.
2. Download the dataset from Kaggle, rename it to `owid-co2-data.csv.zip`, and upload it to Colab (folder icon on the left), or place it in Google Drive at `MyDrive/co2_project/`.
3. Run **Runtime > Run all**. The notebook also saves `ML_results.xlsx` with all result tables.

```
pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl
```

## Repository contents
- `CO2_Forecast_India_FINAL.ipynb`: full analysis, models and forecast
- `ML_results.xlsx`: model comparison, India back-test and forecast tables
- `images/`: charts used in this README

## My contribution
Team project. I trained and compared the models (Naive baseline, Linear Regression, Random Forest and XGBoost), set up the time-based cross-validation, and evaluated them on the unseen 2015-2018 test years.
