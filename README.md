# NYC Taxi Generous Tip Prediction

## About This Project
In this project, I built a machine learning model using New York City Taxi & Limousine Commission (NYC TLC) trip records to predict when a passenger is likely to leave a generous tip (20% or more of the base fare). 

Originally, the problem was framed around alerting drivers to passengers who might not tip. However, flagging non-tippers creates a real risk of drivers skipping rides in certain neighborhoods. Changing the goal to highlight high-tipping trips helps drivers earn more while keeping taxi service fair and accessible for everyone.

## What I Did
- **Data Cleaning & Leakage Prevention:** Filtered for credit card trips (since cash tips aren't recorded in the dataset) and removed post-trip payment columns like `tip_amount` and `total_amount` so the model wouldn't cheat during training.
- **Feature Engineering:** Created rush-hour and time-of-day indicators (`am_rush`, `daytime`, `pm_rush`, `nighttime`) from pickup timestamps and encoded pickup/dropoff locations and vendor IDs.
- **Modeling:** Trained and tuned both a **Random Forest** and an **XGBoost** classifier using 4-fold cross-validation (`GridSearchCV`), optimizing for **F1-score** to balance precision and recall.

## Main Takeaways
- Trip duration, estimated fare, pickup/dropoff zones, and rush-hour timing had the biggest impact on whether a rider tipped generously.
- Reframing predictive models around positive incentives solves business goals without creating unfair outcomes for customers.
