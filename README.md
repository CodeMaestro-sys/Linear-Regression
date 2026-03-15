Student Exam Score Prediction using Linear Regression
📌 Project Overview

This project builds a machine learning model to predict student exam scores based on study-related factors such as attendance, study hours, and previous academic performance.

Using Linear Regression, the model learns the relationship between different student behavior variables and their exam scores.

The goal of this project is to understand how different factors influence academic performance and evaluate how accurately a regression model can predict exam results.

📂 Dataset

The dataset contains information about students and factors affecting their academic performance.

Important Features Used

Hours_Studied

Attendance

Previous_Scores

Tutoring_Sessions

Physical_Activity

Parent_edu_rank

Target Variable

Exam_Score

⚙️ Technologies Used

Python

pandas

NumPy

Matplotlib

Seaborn

scikit-learn

🤖 Machine Learning Workflow

The following steps were followed to build the regression model:

1️⃣ Data Preparation

Loaded dataset using pandas

Removed unnecessary columns (e.g., Resilience Score)

Selected relevant features for prediction

2️⃣ Feature Selection

Independent variables (X):

Hours_Studied
Attendance
Previous_Scores
Tutoring_Sessions

Target variable (y):

Exam_Score
3️⃣ Train-Test Split

The dataset was divided into:

80% Training Data

20% Testing Data

This ensures the model is tested on unseen data.

4️⃣ Model Training

The regression model was trained using:

from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X_train, y_train)
📊 Model Evaluation

The model performance was evaluated using:

R² Score

Measures how well the model explains variation in exam scores.

RMSE (Root Mean Squared Error)

Measures the average prediction error of the model.

📈 Visualizations
1️⃣ Actual vs Predicted Scores

Shows how close the model's predictions are to real exam scores.

2️⃣ Residual Plot

Used to analyze prediction errors and check whether the regression assumptions are satisfied.

📉 Error Analysis

Prediction errors were calculated to identify where the model performed poorly.

Observation:

The model predicts most exam scores reasonably well.

However, it tends to underestimate extremely high exam scores, suggesting that additional factors may influence top-performing students.

📊 Feature Importance

The model coefficients were analyzed to understand which features influence exam scores the most.

This helps interpret how each variable contributes to student performance.

📁 Project Structure
Linear_Regression
│
├── LinearRegression.ipynb
├── cleaned_student_data.csv
└── README.md
🚀 Future Improvements

Possible improvements for this project:

Apply Ridge and Lasso Regression

Use Polynomial Regression

Add more behavioral features

Build a classification model for pass/fail prediction

👨‍💻 Author

Kasak Jha
B.Tech CSE Student