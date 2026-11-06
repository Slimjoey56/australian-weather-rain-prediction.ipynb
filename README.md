# Australian Weather — Rain Classification

A machine learning notebook exploring how historical Australian weather observations can be used for binary rainfall classification.

## Research Question

Can weather measurements help distinguish days with and without rainfall, and how do Logistic Regression and Random Forest compare on this task?

## Dataset and Features

The project uses historical weather observations with fields related to temperature, humidity, wind, pressure, and rainfall.

**Important target-label note:** The existing project description identifies `RainToday` as the prediction target and says it was derived from `RainTomorrow`. These are different prediction tasks. The exact label transformation and feature availability must be checked in the notebook before interpreting the results as next-day rainfall forecasting.

## Approach

1. Explore the dataset and relevant features.
2. Prepare categorical and numerical predictors.
3. Engineer date-related seasonal features.
4. Train Logistic Regression and Random Forest classifiers.
5. Compare classification performance.

## Technologies

- Python
- Pandas
- NumPy
- scikit-learn
- Matplotlib
- Jupyter Notebook

## Reported Result

The earlier README reports a true-positive rate of approximately 70% for Random Forest. This figure has not been independently reproduced here and should be checked against the notebook's evaluation output, target definition, and test-set construction.

## Repository Contents

```text
.
├── australian-weather-rain-prediction.ipynb
└── README.md
```

## Running the Notebook

Install the packages imported in the notebook and open it with Jupyter:

```bash
jupyter notebook
```

A `requirements.txt` file is not currently present, so dependency installation must be completed manually until one is added.

## Limitations and Next Steps

- Verify the target variable and prediction horizon.
- Confirm that no target-derived features leak into the model inputs.
- Report precision, recall, F1-score, confusion matrix, and evaluation split.
- Document the source and date range of the dataset.

## Author

Jehosaphat Brobbey Impiani  
[GitHub](https://github.com/Slimjoey56)