# Iris Flower Classification

Classifies iris flowers as Setosa, Versicolor or Virginica from their sepal and petal measurements. Seven models are compared, before and after hyperparameter tuning.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darshita-builds/Iris-Flower-Classification/blob/main/Iris_Flower_Classification.ipynb)

## Workflow

1. Load and check the data (150 flowers, 4 measurements, no missing values or duplicates)
2. Explore it with histograms, scatter plots and a correlation heatmap
3. Encode the labels and split the data 70/30
4. Train each model, then tune it with cross-validated search
5. Compare precision, recall, accuracy and F1

## Results

| Model | Test accuracy | Test accuracy (tuned) |
|---|---|---|
| **Logistic Regression** | 95.6% | **97.8%** |
| **SVM** | 95.6% | **97.8%** |
| **Neural Network** | 95.6% | **97.8%** |
| XGBoost | 95.6% | 93.3% |
| Decision Tree | 93.3% | 93.3% |
| Random Forest | 93.3% | 93.3% |
| Naive Bayes | 93.3% | 93.3% |

The test set has 45 flowers, so one flower changes accuracy by about 2.2 points. The split is not seeded, so results vary slightly between runs.

## Run it

Open the notebook in Colab with the badge above and upload `Iris.csv` to `/content/`. The dataset is not included in this repo.

## Tech stack

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost
