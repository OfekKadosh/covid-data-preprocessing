# COVID-19 Data Preprocessing Pipeline

Real-world preprocessing of the Our World in Data COVID-19 dataset, building a reproducible scikit-learn pipeline that is ready for modeling.

## What's inside
- Exploration and time-series plots of new cases in four countries
- Train/test split before any preprocessing, to avoid data leakage
- Missing-data analysis: quantifying missingness and classifying mechanisms (MCAR / MAR / MNAR)
- Imputation strategies chosen per column
- Scaling (with before/after distributions) and log transformation of highly skewed features
- One-hot and ordinal encoding
- An end-to-end `ColumnTransformer` + `Pipeline` (imputation → scaling → encoding), fitted on training data only

## Tools
Python · pandas · NumPy · scikit-learn · Matplotlib · seaborn

## How to run
The notebook loads the data directly from the OWID GitHub repository, so no download is needed. Open `covid_preprocessing.ipynb` and run all cells.

*Part of the commentary is in Hebrew. Coursework, Machine Learning course, Ben-Gurion University (2026).*
