# Work-Life Balance: A Machine Learning Analysis

MSc Data Science dissertation project (University of Wolverhampton, 2025). The project looks at what drives work-life balance, using classification, regression and clustering on two public datasets.

## Datasets
The data files are not included in this repository. Download them from Kaggle and place them in the same folder as the notebook.

1. **Impact of Remote Work on Mental Health.** 5,000 synthetic employee records with 20 columns: age, job role, industry, work location, hours, meetings, stress, sleep, region and a 1–5 work-life balance rating.
2. **Wellbeing and Lifestyle Data.** 15,972 survey responses (15,490 after removing duplicates) with 24 lifestyle and habit features and a continuous `WORK_LIFE_BALANCE_SCORE`.

## Method
- **Cleaning:** missing values imputed (`Normal`, `Never`), duplicates removed, categorical variables label-encoded.
- **Exploration:** distributions, correlations and feature-versus-target plots.
- **Clustering:** K-means, with the number of clusters chosen by the elbow method (Yellowbrick).
- **Classification (dataset 1):** logistic regression, decision tree, random forest, SVM and MLP, each tuned with 5-fold `GridSearchCV`.
- **Regression (dataset 2):** linear regression, decision tree, random forest, SVR and MLP regressors, evaluated with R², MSE and MAE.

## Key results
| Task | Model | Test result |
|---|---|---|
| Predict 1–5 WLB rating (dataset 1) | All five classifiers | About 18–19% accuracy, close to chance for 5 classes |
| Predict WLB score (dataset 2) | Linear regression | R² = 0.9997 |
| Predict WLB score (dataset 2) | SVR | R² = 0.9995 |
| Predict WLB score (dataset 2) | Random forest | R² = 0.918 |
| Predict WLB score (dataset 2) | Decision tree | R² = 0.677 |

**Interpretation**
- **Dataset 1:** the features carry almost no signal for the rating. This matches the data being synthetic and randomly generated.
- **Dataset 2:** the score is very close to a linear combination of the lifestyle features, which is why linear models score almost perfectly.
- **Cluster labels:** a separate experiment predicted the K-means cluster labels with 100% accuracy. This only shows that the clusters can be separated using the same features that created them. It says nothing about work-life balance itself.

## How to run
    pip install pandas numpy scikit-learn matplotlib seaborn plotly yellowbrick skforecast
    jupyter notebook wlb_project.ipynb

## Tools
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Plotly, Yellowbrick.
