# Diabetes Patient Readmission Prediction Using Machine Learning and Python

## Academic Project

- University: University of the Cumberlands
- Course: Python Application for Data Analytics in AI
- Course ID: PhDAI-733-B01
- Student: Karthik Reddy Meedimala
- Instructor: Attila Magyar
- Deliverable 2: Model Optimization, Real-World Impact, and Ethical Evaluation

## Project Overview

This project explores how machine learning can help identify patients with diabetes who may be at risk of hospital readmission within 30 days of discharge. The primary objective is to develop and evaluate a Python-based predictive analytics solution that could support healthcare decision-making.

## Dataset

The project uses the Diabetes 130-US Hospitals dataset from the UCI Machine Learning Repository.

- Total hospital encounters: 101,766
- Original columns: 50
- Data collection period: 1999–2008
- Target variable: Hospital readmission within 30 days

Dataset source:
https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008

## Tools and Technologies

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Google Colab
- GitHub

## Project Methodology

1. Data loading and exploration
2. Missing-value analysis and preprocessing
3. Exploratory data analysis and visualization
4. Feature preparation
5. Patient-level training and testing split
6. Machine learning model development
7. Hyperparameter tuning using GridSearchCV
8. Final model evaluation
9. Ethical and demographic fairness analysis
10. Real-world healthcare application

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier
- Dummy Classifier for baseline comparison

Random Forest was selected based on its cross-validation average precision.

## Final Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| Selected Model | Random Forest |
| Validation Average Precision | 0.2017 |
| Test Average Precision | 0.196 |
| Accuracy | 75.2% |
| Precision | 19.2% |
| Recall | 40.3% |
| F1-Score | 0.260 |
| ROC-AUC | 0.656 |

The results demonstrate modest predictive performance. Further validation, calibration, and optimization are necessary before clinical implementation.

## Ethical Considerations

The project considers patient privacy, demographic fairness, algorithmic bias, responsible data usage, and human oversight. Model performance is examined across age, gender, and race groups.

The model is intended to support healthcare professionals rather than replace clinical judgment.

## Real-World Application

A future validated version of this solution could help healthcare professionals identify patients who may benefit from additional discharge planning, follow-up appointments, medication reviews, and care coordination.

These potential benefits have not been clinically validated.

## How to Run the Project

1. Download Diabetes_Readmission.ipynb.
2. Open the notebook in Google Colab.
3. Download the dataset from the UCI repository.
4. Upload diabetic_data.csv to Google Colab.
5. Update the dataset file path in the notebook.
6. Run all notebook cells in sequence.
7. Review the visualizations and model evaluation results.

## Project Files

- Diabetes_Readmission.ipynb: Python implementation and analysis.
- README.md: Project documentation.

## Conclusion

This project demonstrates the application of Python and machine learning to a real-world healthcare problem. It emphasizes model optimization, reproducibility, ethical evaluation, and responsible AI development.

This repository is intended for academic and research purposes and is not a clinically validated medical system.

## Individual Contribution and Version Control

Following the instructor's approval, this project was completed individually by Karthik Reddy Meedimala.

The project covers data preprocessing, exploratory data analysis, model development, hyperparameter tuning, performance evaluation, ethical assessment, and real-world healthcare applications.

Google Colab was used for Python development and experimentation. GitHub was used for source code management, version tracking, project documentation, and reproducibility.

The repository maintains a commit history of the notebook, README documentation, and Python library dependencies.

