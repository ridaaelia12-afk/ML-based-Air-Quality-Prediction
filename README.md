# ML-Based Air Quality Prediction Using Hybrid Feature Engineering

A Machine Learning research project focused on predicting the Air Quality Index (AQI) using meteorological and pollutant-related features. This project compares four classical machine learning regression algorithms and investigates the impact of hybrid feature engineering and seasonal variations on air quality prediction.

## 1. Project Overview

Air pollution is a major environmental and public health concern. Accurate Air Quality Index prediction can help provide early warnings and support informed environmental decisions.

This project implements and evaluates classical machine learning regression models to predict AQI using pollution indicators and meteorological parameters.

The study uses two real-world datasets from Chennai, India, and Mexico City, Mexico, along with an experimentally constructed self-collected dataset.

The primary objective is to investigate how feature engineering and pollutant concentrations influence AQI prediction performance.

## 2. Project Objectives

- Predict Air Quality Index (AQI) using machine learning regression techniques.
- Compare the performance of four classical ML algorithms.
- Analyze the influence of pollutant concentrations on air quality.
- Investigate seasonal variations and their relationship with AQI.
- Develop hybrid features to improve predictive performance.
- Evaluate model generalization across different datasets and geographical locations.

## 3. Datasets

The project uses three datasets:

### A. Chennai AQI Dataset – India
Includes:
- PM2.5
- PM10
- Temperature
- Humidity
- Wind Speed
- Other meteorological variables

### B. Mexico City AQI Dataset – Mexico
Contains pollutant concentrations and weather parameters collected from urban monitoring stations.

### C. Self-Collected Dataset
An experimentally constructed dataset collected through Google Forms.

It uses AQI-derived ranges as continuous prediction targets.

**Target Variables:**
- Air Quality Index (AQI)
- PM2.5

## 4. Technologies and Tools

| Category | Technology |
|---|---|
| Programming Language | Python |
| Domain | Machine Learning |
| Learning Type | Supervised Learning |
| Problem Type | Regression |
| Algorithms | Random Forest, Gradient Boosting, SVR, KNN |
| Data Processing | Feature Engineering and Normalization |
| Data Collection | Google Forms |
| Evaluation | MAE, MSE, RMSE, R² |

## 5. Machine Learning Algorithms

Four regression algorithms were implemented and compared.

### 1. Random Forest Regressor
An ensemble learning algorithm that combines multiple decision trees to capture nonlinear relationships between environmental variables and AQI.

### 2. Gradient Boosting Regressor
Builds decision trees sequentially, with each new model attempting to correct the errors of previous models.

### 3. Support Vector Regressor (SVR)
Uses support vector techniques to model regression relationships and predict continuous AQI values.

### 4. K-Nearest Neighbors Regressor (KNN)
Predicts AQI using nearby observations based on feature-space distances.

## 6. Hybrid Feature Engineering

Feature engineering is a major component of this project.

The following preprocessing and feature construction techniques were used:

**Data Cleaning**
- Missing values were removed or imputed using local averages.
- Erroneous readings, including negative pollutant values, were filtered.

**Pollution Intensity Index**
- Combined PM2.5 and PM10 measurements to construct a pollution intensity feature.

**Wind Influence Vector**
- Combined wind speed and direction to approximate pollutant dispersion potential.

**Numerical Feature Scaling**
- Applied Min-Max normalization to numerical predictors.

**Lag-Based Features**
- Created lag features for pollutant concentrations and meteorological variables to capture temporal dependencies.

**Seasonal Labeling**
- Classified observations into Winter, Summer, Monsoon, and Post-Monsoon categories.

## 7. Model Training and Evaluation

The datasets were divided using an 80:20 training and testing split.

Four standard regression metrics were used:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² | Coefficient of Determination |

These metrics were used to compare prediction accuracy and assess model performance.

## 8. Experimental Results

### A. Chennai Dataset

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Random Forest | 1.0000 | 0.0224 | 0.1396 |
| Gradient Boosting | 0.9999 | 0.0281 | 0.2299 |
| SVR | 0.9967 | 0.1456 | 1.6637 |
| KNN | 0.9991 | 0.4090 | 0.8671 |

### B. Mexico City Dataset

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Random Forest | 0.9985 | 0.0312 | 0.1528 |
| Gradient Boosting | 0.9979 | 0.0425 | 0.2456 |
| SVR | 0.9951 | 0.1584 | 1.7125 |
| KNN | 0.9980 | 0.3957 | 0.8764 |

### C. Self-Collected Dataset

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Random Forest | 31.51 | 1577.09 | 39.71 | 0.4319 |
| Gradient Boosting | 30.31 | 1502.18 | 38.76 | 0.4589 |
| SVR | 42.88 | 3295.11 | 57.40 | 0.1869 |
| KNN | 30.28 | 1509.66 | 38.85 | 0.4562 |

## 9. Key Findings

- Random Forest achieved the strongest overall performance on the Chennai and Mexico City datasets.
- Gradient Boosting also demonstrated highly competitive predictive performance.
- Ensemble-based models performed better than SVR and KNN on the real-world datasets.
- The self-collected dataset produced comparatively moderate prediction performance.
- Pollutant concentrations, particularly PM2.5 and PM10, showed stronger relationships with AQI than seasonal labels.
- Feature engineering played an important role in improving prediction performance.

## 10. Limitations

- Deep learning models such as LSTM and Transformers were not explored.
- Spatial dependencies between monitoring locations were not explicitly modeled.
- The self-collected dataset lacked sufficient variability.
- Seasonal analysis was limited to four categories.
- Extreme pollution events remained challenging to predict accurately.

## 11. Future Improvements

Potential future enhancements include:

- Integrating LSTM and Transformer-based models.
- Developing real-time AQI prediction systems.
- Expanding datasets to include additional cities.
- Incorporating spatial and temporal dependencies.
- Exploring hybrid neural network and tree-based ensemble approaches.
- Improving prediction of extreme pollution events.

## 12. Project Team

**University:** University of Central Punjab (UCP), Lahore, Pakistan

**Department:** ACT



## 13. Research Focus

This project explores the relationship between machine learning, environmental data analysis, and hybrid feature engineering to investigate how classical regression algorithms can support air quality prediction.

---

**Project Category:** Machine Learning / Environmental Data Science

**Project Type:** Academic Research Project

**Task:** Air Quality Index Prediction Using Regression
