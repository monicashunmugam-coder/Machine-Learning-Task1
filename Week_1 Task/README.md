# Superstore Sales Prediction Using Machine Learning

## Project Description
This project builds a Machine Learning model to predict Superstore sales using the Linear Regression algorithm. The model uses product Quantity and Discount as input features and predicts the Sales amount.

## Dataset
The project uses the `Superstore (1).csv` dataset.

- Total records: 9,994
- Total columns: 21
- Input features: `Quantity`, `Discount`
- Target column: `Sales`

## Technologies Used
- Python
- Google Colab
- Pandas
- Scikit-learn

## Machine Learning Algorithm
**Linear Regression**

Linear Regression is used to learn the relationship between the input features (Quantity and Discount) and the target value (Sales).

## Project Workflow
1. Import the required Python libraries.
2. Load the Superstore CSV dataset.
3. View and understand the dataset.
4. Select Quantity and Discount as input features.
5. Select Sales as the target variable.
6. Split the dataset into training and testing sets (75% training and 25% testing).
7. Train the Linear Regression model.
8. Predict sales using the test data.
9. Evaluate the model using Mean Absolute Error and R² Score.
10. Compare actual sales with predicted sales.

## Model Evaluation
The notebook produced the following evaluation results:

- **Mean Absolute Error (MAE):** 274.0092
- **R² Score:** 0.0349

These are the results from the current notebook run. The R² score indicates that the model explains only a small portion of the variation in Sales using Quantity and Discount.

## How to Run
1. Open the notebook `MLtask1 (1).ipynb` in Google Colab.
2. Upload `Superstore (1).csv` to the Colab session.
3. Run the notebook cells in order, from top to bottom.
4. View the model evaluation metrics and the table comparing actual and predicted sales.

## Conclusion
This project demonstrates a basic Machine Learning workflow for sales prediction using Linear Regression. It trains a model with Quantity and Discount and evaluates its predictions against the actual Sales values.
