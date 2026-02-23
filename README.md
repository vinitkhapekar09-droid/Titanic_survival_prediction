🚢 Titanic Survival Prediction
📌 Overview

Built a machine learning model to predict passenger survival using the Kaggle Titanic - Machine Learning from Disaster dataset.

📊 Model Performance

Random Forest – 79% accuracy ✅

Logistic Regression – 77% accuracy

Decision Tree – 76% accuracy

Random Forest performed best due to better generalisation and reduced overfitting.

🛠️ Approach

Handled missing values (Age → median, Embarked → mode)

Encoded categorical variables (Sex, Embarked)

Dropped irrelevant features (Name, Ticket, Cabin)

Extracted new feature as FamilySize using Parch and SibSp

Compared multiple models using accuracy

💡 Key Takeaways

Ensemble methods outperform single decision trees

Proper preprocessing significantly improves results

Model comparison helps select the best-performing algorithm