📌 Summary with Steps

This project predicts students’ exam scores using study habits and academic factors. Lasso Regression is used to both predict scores and automatically remove less important features by shrinking their coefficients to zero.

First, the dataset is loaded and the column names are checked. Relevant features such as hours studied, attendance percentage, sleep hours, and previous scores are selected, with exam score as the target. The data is split into training and testing sets (80:20) and normalized using StandardScaler.

Next, a Lasso Regression model (alpha = 0.5) is trained on the data. The model predicts exam scores and is evaluated using Mean Squared Error (MSE) and R² score. Finally, feature coefficients are analyzed to identify the most important factors influencing student performance.

🔹 Steps
Load the dataset and display first 5 rows
Check and clean column names
Select features and target variable
Split data into training (80%) and testing (20%)
Normalize features using StandardScaler
Train Lasso Regression model (alpha = 0.5)
Predict exam scores
Evaluate using MSE and R² score
Analyze coefficients to find important features.
