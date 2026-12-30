# EV Car Price Prediction in India

## Project Overview

This project uses **Ridge Regression**, a machine learning algorithm, to predict the price of electric cars in India based on selected vehicle specifications.

The model uses three input features:
- **Range**
- **Power**
- **Battery**

The target variable is **Price**.

## Dataset

The project uses the `ev_car_India_dataset` CSV file.

The dataset contains **26 records** and the following six columns:

| Column | Description |
|---|---|
| `Brand` | Electric car brand |
| `Model` | Electric car model |
| `Price` | Price value provided in the dataset |
| `Range` | Driving range value provided in the dataset |
| `Power` | Power value provided in the dataset |
| `Battery` | Battery value provided in the dataset |

The notebook uses `Range`, `Power`, and `Battery` as input features (`X`) and `Price` as the target (`y`).

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook / Google Colab

## Machine Learning Workflow

1. Import the required Python libraries.
2. Load the EV car dataset using Pandas.
3. Select `Range`, `Power`, and `Battery` as input features.
4. Select `Price` as the target variable.
5. Handle missing values using the median.
6. Split the dataset into training and testing sets (80% training and 20% testing).
7. Standardize the input features using `StandardScaler`.
8. Create and train a Ridge Regression model with `alpha=1.0`.
9. Predict prices for the training and testing data.
10. Evaluate the model using MAE, RMSE, and R² score.
11. Compare actual and predicted prices.
12. Test different alpha values to observe their effect on MAE.

## Model Evaluation

The notebook reports the following results for the Ridge Regression model with `alpha=1.0`:

### Training Performance

| Metric | Result |
|---|---:|
| MAE | 6.73 |
| RMSE | 8.00 |
| R² Score | 0.849 |

### Testing Performance

| Metric | Result |
|---|---:|
| MAE | 12.93 |
| RMSE | 13.84 |
| R² Score | 0.635 |

**Note:** These are the results recorded in the notebook. The notebook does not specify the unit of the price values.

## Alpha Comparison

The notebook tests different alpha values for Ridge Regression.

| Alpha | Test MAE |
|---:|---:|
| 0.01 | 12.28 |
| 1 | 12.93 |
| 10 | 13.10 |
| 100 | 16.31 |
| 1000 | 20.66 |

Among the tested values, `alpha=0.01` gives the lowest test MAE.

## How to Run the Project

1. Download or clone this repository.
2. Keep the CSV dataset and notebook in the same working folder.
3. Open `Task_3.ipynb` using Jupyter Notebook or Google Colab.
4. If using Google Colab, upload the CSV dataset and update the CSV file path if necessary.
5. Run the notebook cells in order.

Install the required libraries if they are not already available:

```bash
pip install pandas numpy scikit-learn jupyter
```

## Project Files

```text
EV-Car-Price-Prediction/
│
├── Task_3.ipynb
├── ev_car_India_dataset.csv
└── README.md
```

## Limitations

- The dataset contains only 26 records, so the model has limited training data.
- The predictions may change if the dataset or train-test split changes.
- The model uses only range, power, and battery values. Other factors that may affect EV prices are not included.

## Conclusion

This project demonstrates how Ridge Regression can be used to predict electric car prices from vehicle specifications. It covers data preparation, feature scaling, model training, prediction, evaluation, and comparison of alpha values.
