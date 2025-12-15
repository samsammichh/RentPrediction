🏠 Fair Rent Prediction System (India)
A machine learning–based system that predicts fair rental prices for properties in Indian metropolitan cities and flags overpriced or underpriced listings, helping students and low-income renters avoid unfair housing costs.

📌 Problem Statement
Rental housing markets in Indian metro cities often lack transparency.
Students and low-income workers are frequently overcharged due to information asymmetry, locality bias, and inconsistent pricing.

This project aims to:
-Predict a fair market rent for a property
-Identify listings priced significantly above or below market norms
-Promote pricing transparency using data-driven insights

🎯 Solution Overview
The system uses machine learning regression models trained on large-scale Indian rental data to estimate fair rent based on:
-Property characteristics (BHK, area, bathrooms)
-Furnishing status
-Locality-aware pricing signals
-An automated alert mechanism flags listings that deviate strongly from predicted fair rent.

📊 Dataset
Source: Kaggle – House Rent Prices of Metropolitan Cities in India
Size: ~200,000 listings (cleaned to ~106,000 high-quality records)
Cities: Major Indian metropolitan areas
Key Features:
-Bedrooms (BHK)
-Bathrooms
-Area (sq ft)
-Furnishing status
-Locality
-Property type / layout (used in extended experiments)

🧠 Feature Engineering
Significant performance improvements were achieved through locality-based feature engineering, including:
Locality Cost Index: Median rent per locality
Rent per Sqft (Locality): Median rent-per-sqft for each locality
Average Area (Locality): Median area size by locality
These features capture spatial pricing patterns, which are the strongest drivers of rent.

🤖 Models Used
Random Forest Regressor	Baseline non-linear model
XGBoost Regressor	Boosted tree baseline
CatBoost Regressor	Final model (best performance)
🏆 Final Model Performance (CatBoost)
MAE: ~₹4,800
RMSE: ~₹8,500
R² Score: ~0.70
This represents a >50% reduction in error compared to baseline models.

🚨 Fair Pricing & Overpricing Detection
The system includes an alert mechanism:
Overpriced: Rent > 20% above predicted fair rent
Underpriced: Rent > 20% below predicted fair rent
Fair: Within acceptable market range

Example Output
Predicted Fair Rent: ₹22,300
Status: ⚠️ Overpriced by approx ₹5,700

🧪 Model Evaluation

Train/Test split: 80% / 20%
Evaluation metrics:
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
R² Score

Validation through:
Actual vs Predicted plots
Error distribution analysis
Scenario-based testing (budget, mid-range, premium)

⚠️ Known Limitations
Luxury and ultra-premium rentals (e.g., Bandra West sea-facing apartments) are underrepresented in public datasets.
Predictions for high-end properties may be conservative.
Model performs best for budget and mid-range metro rentals, which form the majority of real-world demand.

🛠 Tech Stack
Programming: Python
ML & Data: Pandas, NumPy, Scikit-learn
Models: CatBoost, XGBoost, Random Forest
Visualization: Matplotlib, Seaborn
Development: Google Colab
Deployment (planned): Streamlit Web App

🚀 Future Enhancements
Separate models for premium vs non-premium properties
Automatic locality lookup in the web app
Integration with real-time listing data (subject to legal constraints)
Explainable AI (SHAP) for feature-level rent breakdown
City-wise dashboards for rental trends
