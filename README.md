AI-Based Product Demand Forecasting and Inventory Optimization System

## Project Overview

This project focuses on predicting future product demand using Deep Learning
and using the prediction to support inventory management decisions.

Two Deep Learning models, LSTM (Long Short-Term Memory) and GRU (Gated
Recurrent Unit), are implemented and compared for demand forecasting.

The model with better performance is selected for future demand prediction.
The predicted demand is then used to calculate safety stock, recommended
inventory level, and reorder quantity.

## Problem Statement

Accurate demand forecasting is important for businesses to maintain the
right amount of inventory.

Overstocking can increase storage costs, while understocking can lead to
product shortages and lost sales.

This project uses historical demand data and Deep Learning techniques to
forecast future demand and support better inventory decisions.

## Objectives

- Analyze historical product demand.
- Perform data preprocessing and exploratory data analysis.
- Build LSTM and GRU demand forecasting models.
- Compare the performance of LSTM and GRU.
- Predict next-day product demand.
- Calculate safety stock and recommended inventory.
- Determine the required reorder quantity.
- Support data-driven inventory management.

## Dataset

The dataset contains 76,000 records and 16 features.

### Important Features

- Date
- Store ID
- Product ID
- Category
- Region
- Inventory Level
- Units Sold
- Units Ordered
- Price
- Discount
- Weather Condition
- Promotion
- Competitor Pricing
- Seasonality
- Epidemic
- Demand

### Target Variable

`Demand`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

## Methodology

1. Data Collection
2. Data Preprocessing
3. Exploratory Data Analysis
4. Time-Series Data Preparation
5. Data Scaling using MinMaxScaler
6. Sequence Creation
7. LSTM Model Training
8. GRU Model Training
9. Model Evaluation
10. Model Comparison
11. Next-Day Demand Forecasting
12. Inventory Optimization

## Deep Learning Models

### LSTM

Long Short-Term Memory (LSTM) is a type of Recurrent Neural Network
designed to learn patterns from sequential and time-series data.

### GRU

Gated Recurrent Unit (GRU) is another Recurrent Neural Network architecture
that uses gates to learn important information from sequential data.

Both models were trained using historical demand sequences.

## Model Configuration

Sequence Length:

30 days

The models use the previous 30 days of demand to predict future demand.

### LSTM Architecture

- LSTM: 64 units
- Dropout: 0.2
- LSTM: 32 units
- Dropout: 0.2
- Dense: 16 units
- Output: 1 unit

### GRU Architecture

- GRU: 64 units
- Dropout: 0.2
- GRU: 32 units
- Dropout: 0.2
- Dense: 16 units
- Output: 1 unit

## Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

## Results

| Model | MAE | RMSE | MAPE |
|-------|-----|------|------|
| LSTM | 28.83 | 36.35 | 44.28% |
| GRU | 27.32 | 34.63 | 40.96% |

### Best Model

GRU performed better than LSTM because it achieved lower MAE, RMSE,
and MAPE values.

Therefore, GRU was selected as the final forecasting model.

## Next-Day Forecast

The GRU model predicted the next-day demand as approximately:

**106.03 units**

## Inventory Optimization

The inventory calculation was performed using the predicted demand and
a 20% safety-stock rule.

| Parameter | Value |
|-----------|-------|
| Current Inventory | 383 units |
| Predicted Demand | 106.03 units |
| Safety Stock | 21.21 units |
| Recommended Stock | 127.24 units |
| Reorder Quantity | 0 units |

Since the current inventory is higher than the recommended inventory level,
no additional reorder is required.

## Conclusion

The project demonstrates how Deep Learning can be used for product demand
forecasting and inventory management.

Both LSTM and GRU models were successfully implemented and evaluated.
The GRU model achieved better performance than LSTM based on MAE, RMSE,
and MAPE.

The predicted demand was then used to calculate safety stock and inventory
requirements. The result showed that the available inventory was sufficient,
so no additional stock was required.

## Future Scope

- Forecast demand for multiple products and stores.
- Include price, promotions, weather, and competitor pricing as model inputs.
- Generate 7-day, 14-day, or 30-day demand forecasts.
- Explore advanced models such as Transformer and Bidirectional LSTM.
- Improve inventory optimization using lead time and ordering costs.
- Integrate real-time sales and inventory data.
- Generate automated low-stock alerts.

## Project Structure

```text
AI-Demand-Forecasting-Inventory-Optimization/
│
├── demand_forecasting.ipynb
├── README.md
├── requirements.txt
├── data/
├── images/
└── results/