## Project Overview
This project uses machine learning to predict food waste in businesses and support more informed purchasing decisions. It aligns with UN Sustainable Development Goal 12: Responsible Consumption and Production.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- IPyWidgets

## Dataset
The project uses a synthetic food waste dataset containing 8,000 records and 16 variables.

Dataset: https://www.kaggle.com/datasets/vinay24baghira/ai-powered-food-waste-management-dataset-v1

## Machine Learning Models
- Linear Regression
- Random Forest Regression

The models are evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE) and R².

## How to Run
1. Download the dataset from Kaggle.
2. Open the notebook in Google Colab.
3. Upload the dataset.
4. Run all code cells.
5. Enter inventory information into the prediction interface.

## Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 4.32 | 7.90 | 0.796 |
| Random Forest | 1.36 | 4.69 | 0.928 |

Random Forest was selected as the preferred model
because it achieved lower prediction errors and
a higher R² score on the testing dataset.

## Limitations
The dataset is synthetic. Further testing using real business data would be required before commercial implementation.
