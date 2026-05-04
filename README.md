# Super-AI-Engineer-SS6_Ad-Ecosystem-and-CTR-prediction
CTR Prediction for Real-Time Bidding (RTB) Ecosystem
This repository contains an end-to-end machine learning pipeline for predicting Click-Through Rate (CTR) in a Real-Time Bidding environment. The project was developed as part of the Super AI Engineer Hackathon, focusing on model performance within a 100ms latency constraint.  
+4

📑 Project Overview
In the ad ecosystem, the transition from a brand budget to a browser render must occur in under 100 milliseconds. Within this window, Demand-Side Platforms (DSPs) must run CTR models to determine bidding prices for millions of auctions per second.  
+3

The RTB Process

User Loads Page: The Supply-Side Platform (SSP) detects an available ad slot.  

Bid Request: Contextual signals (site ID, device type, etc.) are broadcasted to exchanges.  

CTR Modeling: Each DSP runs its prediction model to calculate the bid price based on the Predicted CTR.  

Auction: The highest bidder wins but pays the second-highest price (Second-Price Auction).  

🛠️ Pipeline Implementation
1. Feature Engineering: RFM Analysis

To enhance the predictive power of the model, I implemented a custom RFM (Recency, Frequency, Monetary) scoring system:

Recency: Calculates the time (in hours) since the user's last observed impression.

Frequency: Counts the number of historical impressions associated with each user_id.

Monetary (CTR): Aggregates the historical_user_ctr to identify high-engagement segments.

RFM Segment: Concatenates R, F, and M scores into a single categorical feature for model processing.

2. Data Preprocessing

Missing Value Imputation: Null values in categorical features like site_id, app_id, and site_domain were imputed as "Unknown" to preserve semantic meaning.

High-Cardinality Management: Features like user_id and ad_id were managed using the CatBoost native handling of categorical variables.

3. Model Architecture

I utilized CatBoost for its efficiency with categorical data and its ability to optimize for Logloss, which is essential for probability calibration:

Iterations: 5000

Learning Rate: 0.05

Task Type: GPU (Google Colab Tesla T4) (with Early Stopping at 50 rounds to prevent overfitting)

📊 Evaluation & Metrics
The model is evaluated using Normalized Cross-Entropy (NCE), which measures the predictive improvement over a naive baseline.

Results
The model successfully improved upon the challenge baseline by providing better probability calibration.

Metric Score
- Private Baseline Score,0.917833
- My Final Score,0.899221
