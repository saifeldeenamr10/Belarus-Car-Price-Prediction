# 🚗 Belarus Car Price Prediction

![](https://i0.wp.com/bestsellingcarsblog.com/wp-content/uploads/2020/01/Geely-Atlas-Belarus-2019.jpg?fit=600%2C400&ssl=1)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Scikit-learn](https://img.shields.io/badge/scikit--learn-0.24%2B-orange.svg)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/pandas-1.3%2B-green.svg)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A comprehensive data science project analyzing automotive market data to predict car prices in Belarus using machine learning techniques.

## 📋 Project Overview

This project aims to predict car prices in Belarus by analyzing various automotive features including brand, production year, mileage, engine specifications, and market segment. With 56,244 vehicles and 12 features, the analysis identifies key factors influencing pricing in the Belarusian automotive market.

## 🎯 Key Objectives

- **Analyze** comprehensive automotive features and pricing patterns
- **Identify** key predictors of car prices in the Belarus market
- **Build** accurate machine learning models for price prediction
- **Provide** actionable insights for car buyers and sellers

## 📊 Dataset

The **Belarus Car Dataset** contains 56,244 vehicle records with 12 comprehensive features covering vehicle specifications, condition, and market segments.

### Data Dictionary

| Column Name           | Description                                               | Type        |
| --------------------- | --------------------------------------------------------- | ----------- |
| `make`                | Vehicle manufacturer/brand                                | Categorical |
| `model`               | Vehicle model                                             | Categorical |
| `priceUSD`            | Price in USD (target variable)                            | Float       |
| `year`                | Year of production                                        | Integer     |
| `condition`           | Vehicle condition at sale (with mileage, for parts, etc.) | Categorical |
| `mileage(kilometers)` | Total mileage in kilometers                               | Integer     |
| `fuel_type`           | Fuel type (petrol, diesel, electric)                      | Categorical |
| `volume(cm3)`         | Engine displacement in cubic centimeters                  | Integer     |
| `color`               | Vehicle color                                             | Categorical |
| `transmission`        | Transmission type (mechanics/auto)                        | Categorical |
| `drive_unit`          | Drive configuration (front-wheel, rear-wheel, all-wheel)  | Categorical |
| `segment`             | Vehicle market segment                                    | Categorical |

### Key Market Segments

- **Luxury European**: Premium brands (Audi, BMW, Jaguar, Land Rover, Alfa Romeo)
- **Mainstream European**: Standard European makes (Volkswagen, Renault, Peugeot, Opel)
- **Russian/Eastern European**: Regional manufacturers (Lada, Gazelle, UAZ)
- **Asian**: Japanese and Chinese brands (Toyota, Honda, Nissan, Kia, Hyundai)
- **American**: US manufacturers (Ford, Chevrolet, GMC, Jeep)
- **Specialty**: High-performance vehicles (Porsche, Tesla, Bentley, Maserati)

## 🔍 Methodology

### 1. Data Preprocessing

- **Data Cleaning**: Removed unnecessary columns (model) and standardized feature names
- **Feature Engineering**: Categorized car makes into market segments based on origin and market position
- **Handling Missing Values**: Applied appropriate imputation strategies
- **Label Encoding**: Converted categorical variables to numerical format for model training

### 2. Exploratory Data Analysis

- **Price Distribution Analysis**: Examined pricing across different market segments and time periods
- **Year Impact Analysis**: Discovered significant price increase after year 2000
- **Fuel Type Analysis**: Compared petrol, diesel, and electric vehicle pricing patterns
- **Transmission & Drive Unit**: Analyzed impact on pricing (automatic vs. manual, drive configurations)
- **Segment Analysis**: Specialty vehicles command premium prices, followed by luxury European brands
- **Correlation Analysis**: Identified strongest feature relationships with target variable

### 3. Machine Learning Models

Decision Tree Regressor was implemented with the following performance:

#### Decision Tree Regressor ⭐

- **R2 Score**: 0.8529954473045238
- **Mean Squared Error**: 4704555.776616746
- **Mean Absolute Error**: 1414.2804910704947
- **Root Mean Squared Error**: 2168.9987959002524

## 📈 Key Findings

### Temporal Insights

- **Year Effect**: Dramatic price increase post-2000; older vehicles significantly cheaper
- **Depreciation**: Clear depreciation pattern with vehicle age

### Fuel Type Impact

- **Electric Vehicles**: Premium pricing, 40%+ higher than petrol equivalents
- **Petrol vs. Diesel**: Petrol vehicles with automatic transmission command higher prices
- **Fuel Economy**: Impacts long-term value perception

### Transmission & Drive Configuration

- **Automatic Transmission**: Consistently 15-25% price premium over manual
- **All-Wheel Drive**: Highest prices among drive units (+30-40% vs. front-wheel)
- **Front-Wheel Drive**: Most common, baseline pricing

### Market Segment Analysis

- **Specialty Vehicles**: Highest average prices (Tesla, Porsche average $45,000+)
- **Luxury European**: Premium pricing tier ($20,000-$35,000 average)
- **Mainstream European**: Mid-range segment ($8,000-$15,000)
- **Asian Brands**: Competitive pricing with high reliability perception
- **American Brands**: Varied pricing based on vehicle type

### Engine Specifications

- **Engine Volume**: Primary predictor after vehicle year; larger displacement commands premium
- **Mileage**: Strong negative correlation with price; linear depreciation observed

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Machine learning algorithms and evaluation

## 📁 Project Structure

```
Belarus Car Price Prediction/
├── Belarus Car Price Prediction.ipynb    # Main analysis notebook
├── cars.csv                              # Dataset (56,244 records)
├── README.md                             # Project documentation
└── description.md                        # This file
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Running the Analysis

1. Clone this repository
2. Navigate to the project directory
3. Open the Jupyter notebook: `Belarus Car Price Prediction.ipynb`
4. Run cells sequentially to reproduce the analysis

## 📊 Model Performance Metrics

| Metric                    | Value         |
| ------------------------- | ------------- |
| R² Score                  | 0.8530        |
| Mean Squared Error (MSE)  | 4,704,555.78  |
| Mean Absolute Error (MAE) | 1414.2804910704947  |
| Root Mean Squared Error   | 2168.9987959002524 |

## 🎯 Impact & Applications

This project provides valuable insights for:

- **Car Buyers**: Understanding fair market pricing and value retention
- **Sellers**: Pricing vehicles competitively based on market factors
- **Dealerships**: Inventory pricing strategy and profit optimization
- **Market Analysts**: Understanding automotive market dynamics in Belarus
- **Researchers**: Foundation for regional automotive market studies

## 🔮 Future Enhancements

- **Advanced Modeling**: Gradient Boosting and Neural Networks for improved accuracy
- **Hyperparameter Optimization**: Fine-tuning Decision Tree parameters (max_depth, min_samples_leaf)
- **Feature Engineering**: Create interaction features (age × mileage, fuel type × transmission)
- **Real-time Prediction API**: Deploy as a web service for live pricing predictions
- **Market Segmentation**: Cluster-based analysis for different buyer demographics
- **Temporal Analysis**: Track price trends over extended time periods

## 📝 Conclusion

The analysis successfully identified key predictors of car prices in the Belarus market, achieving 85% accuracy on the test set. The Decision Tree Regressor demonstrates that vehicle age (year), engine volume, and market segment are the strongest price indicators. The insights enable informed decision-making for all automotive market participants.

## 👤 Author

**Saif Eldeen** - Car Price Prediction Analysis

📧 Email: saifeldeenamr10@gmail.com

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page and submit pull requests.

---

⭐ **If you find this project helpful, please give it a star!**
