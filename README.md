# CSCU9M5-ForestFire-Prediction

## Project Overview
This project is an assignment for the CSCU9M5 course. The goal is to **build a binary classification model** to predict whether the burned area of a forest fire exceeds 4% based on meteorological and geographical data.

**Core Task**: Use machine learning methods to train and optimize three different classification models on the provided `forestfires_classification.csv` dataset.

## Data Understanding and Preprocessing
- **Data Source**: The "Forest Fires" dataset from the UCI Machine Learning Repository.
- **Target Variable**: `area` (Binarized to T/F, indicating whether the area > 4%)
- **Key Preprocessing Steps**:
    1.  **Variable Transformation**: Converted `month` and `day` from categorical to continuous variables.
    2.  **Handling Skewness**: Applied **normalization (Normalize to [0,1])** to the `rain` variable to address its extreme right-skewed distribution and prevent model bias.
    3.  **Data Splitting**: Employed a stratified split of 70% (Training), 15% (Validation), and 15% (Testing) to ensure consistent data distribution.

## Modeling and Tuning
Three types of models were trained and evaluated using the **Orange3** visual tool, with three different hyperparameter combinations tried for each type:

| Model Type | Hyperparameter Configuration (Example) | Validation F1 Score (Macro-Avg) |
| :--- | :--- | :--- |
| **Random Forest** | Variations in number of trees, depth, etc. | 0.641 - 0.706 |
| **Logistic Regression** | Regularization strength (C), class balancing | 0.407 - **0.743** |
| **SVM** | Kernel function (Linear/RBF), C, gamma | 0.579 - 0.613 |

**Model Selection**: Based on the **Macro-Average F1 Score** on the validation set, the **Logistic Regression model with "no regularization and class balancing enabled"** was selected as the best model, achieving an F1 score of **0.743** on the validation set.

## Final Results and Evaluation
The final model was evaluated on a **held-out test set (15%)**:

### Confusion Matrix (Percentages)
| Actual \ Predicted | Predicted: F | Predicted: T |
| :--- | :--- | :--- |
| **Actual: F** | 67.6% | 32.4% |
| **Actual: T** | 20.5% | **79.5%** |

*Total Samples: 78*

**Key Findings**:
1.  **Model Effectiveness**: The model performs well in identifying the positive class (T, area>4%), achieving a **Recall of 79.5%**.
2.  **Primary Error**: There is a high **False Positive Rate**, with 32.4% of actual negative class (F) instances incorrectly predicted as positive (T). In practical applications, this could lead to "false alarms."
3.  **Model Limitation**: Due to class imbalance in the training data (F class samples significantly outnumber T class), there is an inherent bias in the model's predictions.

## How to Reproduce Results
1.  **Environment Setup**: Install the [Orange3](https://orangedatamining.com/) data mining tool.
2.  **Open Workflow**: Open the `orange_workflow/forestfire_analysis.ows` file from this project in Orange.
3.  **Load Data**: Ensure the "File" widget in the workflow points to the correct path of `data/forestfires_classification.csv`.
4.  **Execute**: After connecting all widgets, click the "Run" button in the top-left corner of the workflow canvas to execute the entire analysis pipeline and view all intermediate and final results.

## References
1.  [How to interpret a confusion matrix for a machine learning model](https://www.evidentiyai.com/classification-metrics/confusion-matrix)
2.  Cortez, P., & Morais, A. (2007). A Data Mining Approach to Predict Forest Fires using Meteorological Data. In *New Trends in Artificial Intelligence*.

---
**StudentID**: [202316801522]
**Course**: CSCU9M5
