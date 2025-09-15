Churn Prediction using Machine Learning

This project demonstrates how to build, evaluate, and optimize machine learning models for customer churn prediction. It uses classification algorithms such as Support Vector Machine (SVM), Random Forest (RF), and K-Nearest Neighbors (KNN), along with hyperparameter tuning and model evaluation techniques.
churnprediction-main/
│-- churn.csv                # Dataset
│-- churn_prediction.py      # Main Python script
│-- README.md                # Project documentation

⚙️ Features

Data preprocessing (handling categorical variables, standardization)
Model evaluation with cross-validation
Comparison of multiple classifiers (SVM, RF, KNN)
ROC curve and AUC calculation
Hyperparameter tuning using GridSearchCV
Feature importance visualization for interpretability


The dataset (churn.csv) contains customer details, including call usage, service plans, and churn status.

Target variable: Churn?
Converted into binary (1 = churn, 0 = not churn)

🚀 Models Used

Support Vector Machine (SVM)
Random Forest (RF)
K-Nearest Neighbors (KNN)


📈 Results

Models evaluated using accuracy score
ROC Curve plotted for performance visualization
GridSearchCV applied to Random Forest for best parameter selection
Feature importance analysis to understand the drivers of churn

🔧 Installation & Usage
1. Clone the repository
git clone https://github.com/Nadeem-Ur-Rahiman/churnprediction-main.git
cd churnprediction-main

2. Install dependencies
pip install -r requirements.txt

3. Run the script
python churn_prediction.py

📦 Dependencies

Python 3.x
pandas
numpy
scikit-learn
matplotlib
seaborn

requirements.txt : 

pandas
numpy
scikit-learn
matplotlib
seaborn

Save this as **requirements.txt** in your repo root so users can install everything with:

pip install -r requirements.txt



📌 Example Output

Accuracy comparison of classifiers
ROC Curve with AUC value
Best parameters from GridSearchCV
Feature importance bar chart


🧑‍💻 Author
Nadeem-Ur-Rahiman
