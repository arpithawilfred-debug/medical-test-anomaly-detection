# Medical Test Anomaly Detection Using Isolation Forest

## Project Overview

This project focuses on identifying unusual patterns in medical test records using **Unsupervised Machine Learning**.

The project uses the Isolation Forest algorithm to detect anomalous patient records based on numerical and categorical medical features. Unlike traditional supervised learning, the model does not use disease labels during training.

The objective is to explore unusual patterns in medical test data and understand how anomaly detection can support exploratory medical data analysis.

## Dataset

- **Dataset:** Chronic Kidney Disease Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset ID:** 336
- **Records:** 400 patient records
- **Original Features:** 24
  - 14 numerical features
  - 10 categorical features

Dataset link: https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- UCI Machine Learning Repository

## Project Workflow

1. **Dataset Collection:** Retrieved the Chronic Kidney Disease dataset from the UCI Machine Learning Repository.

2. **Data Exploration:** Examined dataset dimensions, feature types, missing values and categorical distributions.

3. **Data Cleaning:** Handled missing values and converted numerical features into appropriate data types.

4. **Data Preprocessing:**
   - Median imputation for numerical features.
   - Most frequent value imputation for categorical features.
   - One-hot encoding for categorical variables.
   - Standard scaling for numerical features.

5. **Model Training:** Implemented the Isolation Forest algorithm with 200 estimators.

6. **Anomaly Detection:** Identified unusual patient records using anomaly predictions and anomaly scores.

7. **Anomaly Investigation:** Compared numerical and categorical features between normal and anomalous records.

8. **Model Stability Analysis:** Evaluated prediction consistency across five different random seeds.

9. **Exploratory Label Comparison:** Compared model predictions with the original CKD labels separately from model training.

10. **Visualization:** Created graphs to understand anomaly distributions, feature differences, CKD label comparisons and PCA projections.

## Model Details

**Algorithm:** Isolation Forest

- Number of estimators: 200
- Contamination: Auto
- Random state: 42 (initial model)

Isolation Forest identifies anomalies by isolating observations that differ from the overall data distribution.

## Results

The initial model produced the following results:

| Classification | Number of Records |
|---|---:|
| Normal | 295 |
| Anomaly | 105 |
| Total | 400 |

**Anomaly Percentage:** 26.25%

### Model Stability

The model was tested using five different random seeds.

| Stability Classification | Records |
|---|---:|
| Consistent Normal | 287 |
| Consistent Anomaly | 108 |
| Unstable | 5 |

### Exploratory Comparison with Original CKD Labels

The initial model's anomaly predictions were compared with the original dataset labels.

| Actual Label | Predicted Normal | Predicted Anomaly |
|---|---:|---:|
| Not CKD | 150 | 0 |
| CKD | 145 | 105 |

This comparison showed that the 105 records flagged as anomalies belonged to the CKD-labelled group in this dataset.

These results represent exploratory agreement with the dataset labels, not independent diagnostic performance.

## Key Observations

- Anomalous records showed higher average blood glucose, blood urea and serum creatinine values.
- Lower average hemoglobin and packed cell volume values were observed in the anomaly group.
- Several categorical features also showed differences between normal and anomalous records.
- The model produced consistent classifications for 395 out of 400 records across the five stability runs.

## Limitations

- The dataset contains only 400 patient records.
- Missing values required imputation.
- Statistical anomalies do not necessarily represent medical abnormalities.
- Model predictions may vary with parameter settings and random initialization.
- The comparison with original CKD labels was performed on the same dataset used for model training.
- The model has not undergone independent clinical validation.

## Future Scope

- Evaluate the model using independent medical datasets.
- Experiment with additional unsupervised anomaly detection algorithms.
- Explore feature importance and explainability techniques.
- Develop an interactive dashboard for anomaly exploration.
- Investigate the model's usefulness with appropriate clinical expertise.

## Disclaimer

This project is developed for educational and research purposes only. The model identifies statistical anomalies in medical test records and is **not a medical diagnostic system**. Its predictions should not be used to make clinical decisions.

## Author

Developed as a Data Science academic project.
