# Business Case Analysis

## B1. Problem Formulation

### (a) Machine Learning Problem

The objective is to predict the number of items sold for each store under different promotions.

* **Target Variable:** items_sold
* **Input Features:** promotion_type, store_size, location_type, competition_density, is_weekend, is_festival, time-based features (month, year, day_of_week)
* **Type of Problem:** Supervised Regression

This is a regression problem because the output variable (items_sold) is continuous.

---

### (b) Why Items Sold Instead of Revenue

Revenue depends on pricing, which may vary across promotions and stores. Using revenue can mislead the model, as higher revenue does not always indicate higher demand.

Items sold is a better metric because it directly reflects customer demand and purchasing behavior.

This illustrates an important principle:
**The target variable should align closely with the actual business objective.**

---

### (c) Better Modelling Strategy

Using a single global model may not capture differences across stores.

A better approach is:

* Cluster stores based on location and behavior, then build separate models
  OR
* Use store-specific models

This improves accuracy because different stores respond differently to promotions.

---

## B2. Data and EDA Strategy

### (a) Data Joining Strategy

The data comes from multiple tables:

* Transactions
* Store attributes
* Promotion details
* Calendar data

These should be joined using:

* store_id
* transaction_date

The final dataset should have:
**One row per store per day**

Aggregations may include:

* Total items sold per day
* Average basket size
* Promotion applied on that day

---

### (b) EDA Plan

Before modelling, the following analysis should be performed:

1. **Promotion vs Sales**

   * Understand which promotions perform best
   * Helps in feature importance

2. **Store Size vs Sales**

   * Larger stores may sell more
   * Helps model scaling

3. **Seasonal Trends**

   * Identify patterns across months or festivals
   * Helps in time-based features

4. **Competition Density Impact**

   * Higher competition may reduce sales
   * Important for prediction accuracy

---

### (c) Handling Imbalance

If 80% of transactions have no promotion:

* The model may ignore promotional effects
* Predictions may be biased

Solutions:

* Use resampling techniques
* Assign weights to promotional data
* Build separate models for promotional vs non-promotional data

---

## B3. Model Evaluation and Deployment

### (a) Train-Test Strategy

Use a **time-based split**:

* Train on older data
* Test on recent data

Random split is inappropriate because it breaks time order and causes data leakage.

Evaluation metrics:

* **RMSE:** penalizes large errors
* **MAE:** gives average prediction error

Both help understand model performance in business terms.

---

### (b) Model Explanation

Different recommendations for the same store in different months may be due to:

* Seasonal effects (festivals, holidays)
* Changes in customer behavior
* Promotion effectiveness varying by time

Feature importance can help identify:

* Which features influenced the decision
* Why one promotion is better in one month than another

---

### (c) Deployment Process

1. Save the trained model using joblib
2. Prepare new monthly data using the same preprocessing steps
3. Load the model and generate predictions

Monitoring:

* Track RMSE and MAE over time
* Detect performance degradation
* Retrain model when accuracy drops

This ensures the model remains reliable and effective.