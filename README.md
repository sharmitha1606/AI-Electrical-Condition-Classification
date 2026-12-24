# AI-Based Electrical Condition Classification Using Machine Learning

## Project Overview
This project uses Machine Learning to classify electrical operating conditions using voltage and current measurements.

## Aim
To develop an AI-based system that analyses electrical parameters and predicts the electrical operating condition.

## Input Parameters
- Ia – Phase A Current
- Ib – Phase B Current
- Ic – Phase C Current
- Va – Phase A Voltage
- Vb – Phase B Voltage
- Vc – Phase C Voltage

## Dataset
- Total records: 12,001
- Training records: 9,600
- Testing records: 2,401
- Target column: Output (S)

## Algorithms Used
1. Decision Tree
2. Random Forest

## Technologies
- Python
- Kaggle Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## Model Validation Results

| Model | 5-Fold Average Accuracy |
|---|---:|
| Decision Tree | 98.88% |
| Random Forest | 99.73% |

## Project Output
The trained model predicts:
- Class 0 – Normal / No Fault
- Class 1 – Fault

## Project Structure
- `project.ipynb` – Complete Python implementation
- `results/` – Project output screenshots

## Conclusion
This project demonstrates how machine learning can classify electrical operating conditions using voltage and current data. Random Forest achieved the higher average cross-validation accuracy in this experiment.

**Note:** This is a software-based dataset classification project and has not been validated using live electrical equipment.
