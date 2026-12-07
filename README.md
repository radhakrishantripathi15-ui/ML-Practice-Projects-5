
# Hotel Booking Cancellation Prediction

## Dataset
Hotel Booking Demand Dataset
Kaggle: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

The dataset contains hotel booking information for City Hotels
and Resort Hotels.

## Problem Statement
The objective is to predict whether a hotel booking will be
canceled using reservation and customer-related information.

## Data Cleaning
- Removed the company column due to excessive missing values.
- Filled missing children values using the median.
- Filled missing country values with Unknown.
- Filled missing agent values with Unknown.
- Removed duplicate rows.
- Final dataset: 87389 rows and 31 columns.

## Exploratory Data Analysis
Visualizations included:
1. Booking cancellation distribution.
2. Bookings by hotel type.
3. Cancellation by hotel type.
4. Lead time distribution.
5. Cancellation by meal type.
6. Cancellation by market segment.
7. Monthly booking distribution.
8. Average daily rate distribution.
9. Lead time versus cancellation.

## Machine Learning
Algorithm: Logistic Regression

Accuracy: 80.64%
ROC-AUC: 0.8648

## Conclusion
The project develops a machine learning model to predict
hotel booking cancellations using booking-related features.
The model performance is evaluated using accuracy, precision,
recall, F1-score, confusion matrix and ROC-AUC.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.
