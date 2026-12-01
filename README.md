# MULTIPLE_REGRESSION_FOR_MACHINE_LEARNING
Multiple linear regression is a machine learning algorithm used to predict a continuous outcome based on multiple explanatory variables.
#### Warehouse Robot Energy Estimation 

This repository contains a **Multiple Linear Regression** model designed to estimate the energy consumption (in Watt-hours) of a small warehouse robot based on two key continuous variables: **Distance Travelled** and **Payload Weight**. 

####  Scenario & Problem Statement

In automated warehousing, predicting a mobile robot's energy usage is crucial for battery management and route optimization. This project models the continuous relationship between physical trip parameters and total consumed energy (Wh). 

#### Mathematical Formulation

The system utilizes an **Ordinary Least Squares (OLS)** Multiple Linear Regression model: 

Yi=β0+β1X1i+β2X2i+ϵicap Y sub i equals beta sub 0 plus beta sub 1 cap X sub 1 i end-sub plus beta sub 2 cap X sub 2 i end-sub plus epsilon sub i
𝑌𝑖=𝛽0+𝛽1𝑋1𝑖+𝛽2𝑋2𝑖+𝜖𝑖
 

Where: 

* **

Yicap Y sub i
𝑌𝑖
⁠**: Predicted Energy Consumption (Energy_Wh)
* **

X1icap X sub 1 i end-sub
𝑋1𝑖
⁠**: Distance Travelled (Distance_m)
* **

X2icap X sub 2 i end-sub
𝑋2𝑖
⁠**: Payload Weight (Payload_kg)
* **β₀**: Intercept (Baseline idle energy consumption)
* **β₁, β₂**: Partial Regression Coefficients

####  Tech Stack & Dependencies

* **Language:** Python
* **Data Manipulation:** pandas, numpy
* **Machine Learning:** scikit-learn
* **Visualization:** matplotlib

####   Model Insights & Parameters

After training on a 75/25 train-test split, the OLS algorithm yielded the following weights: 

* **Intercept (β₀):** 2.0327 Wh *(Baseline idle consumption)*
* **Distance Coefficient (β₁):** 0.4910 Wh/m *(Energy increase per meter)*
* **Payload Coefficient (β₂):** 1.5785 Wh/kg *(Energy increase per kilogram)*

####  Final Equation:

Energy (Wh)=2.0327+0.4910×(Distance_m)+1.5785×(Payload_kg)Energy (Wh) equals 2.0327 plus 0.4910 cross open paren Distance_m close paren plus 1.5785 cross open paren Payload_kg close paren
Energy (Wh)=2.0327+0.4910×(Distance_m)+1.5785×(Payload_kg)
 

#### Model Evaluation (Test Set Results)

The model shows exceptional predictive power with the following regression metrics: 

MetricValue
****Mean Squared Error (MSE)****
0.0546
****Root Mean Squared Error (RMSE)****
0.2336 Wh
****R² Score (Coefficient of Determination)****
**0.9929 (99.29%)**

####  Quick Start & Usage

python

from sklearn.linear_model import LinearRegression

# Features: [Distance_m, Payload_kg]
model = LinearRegression()
# ... (after training on the dataset)

# Predict energy for 10 meters travel with a 2 kg payload
prediction = model.predict([[10, 2]])
print(f"Predicted Energy: {prediction[0]:.2f} Wh") 
# Output: ~10.10 Wh

Use code with caution.

Copy code text to clipboard.

####  Connect with Me

* **GitHub:** [misbahimrandhoria2010-cyber](https://github.com/misbahimrandhoria2010-cyber)
* **Developer:** Misbah Imran

*Developed as part of the Robotics Energy Analytics workflow.*
