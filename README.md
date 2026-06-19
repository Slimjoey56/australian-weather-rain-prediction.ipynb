# Australian Weather Rain Prediction

## Project Overview

This project uses machine learning to predict whether it will rain tomorrow in Australia based on historical weather observations.

Two classification models were developed and compared:

* Random Forest Classifier
* Logistic Regression

## Dataset

The project uses the Australian weather dataset containing historical weather measurements such as:

* Temperature
* Humidity
* Wind speed and direction
* Pressure
* Rainfall

Target variable:

* `RainToday` (derived from the original `RainTomorrow` column to prevent data leakage)

## Objectives

* Perform exploratory data analysis
* Engineer seasonal features from dates
* Build preprocessing pipelines
* Train and optimize machine learning models
* Evaluate model performance using classification metrics
* Compare model effectiveness for rainfall prediction

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

## Results

The Random Forest Classifier achieved the best overall performance and a True Positive Rate of 70%, demonstrating stronger capability in identifying rainy days compared to Logistic Regression.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/australian-weather-rain-prediction.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open:

```text
australian-weather-rain-prediction.ipynb
```
