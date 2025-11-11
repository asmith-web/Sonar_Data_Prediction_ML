This project is a binary classification task using a Logistic Regression model to distinguish between rocks ('R') and mines ('M') based on sonar data.

Here's a breakdown of the steps performed in the notebook:

Load Data: The sonar data is loaded from a CSV file named sonar data.csv into a pandas DataFrame.
Data Inspection: Basic information about the DataFrame, such as data types and non-null counts, is checked using df.info(). The presence of missing values is also checked using df.isnull().sum(). The distribution of the target variable ('R' and 'M') is examined using value_counts().
Data Splitting: The data is split into features (x) and the target variable (y). Then, the data is divided into training and testing sets using train_test_split.
Model Training: A Logistic Regression model is initialized and trained on the training data (x_train, y_train).
Model Evaluation: The trained model's performance is evaluated using the accuracy score on both the training and testing sets.
Prediction: A sample input data point is used to demonstrate how to make predictions with the trained model.
The model achieved an accuracy of approximately 83.4% on the training data and 85.7% on the test data, indicating good generalization to unseen data.

