New York Airbnb High-Demand Classification — Binary Classification & Cross-Validation (R)


Project Overview

This end-to-end data science project analyzes short-term rental listings in New York City (n = 1,237) to identify what drives top-tier booking demand (high_demand, defined as top-25% occupancy). Using R in Google Colab, I conducted data cleaning, exploratory data analysis (EDA), domain-specific feature engineering, 5-fold cross-validation, and binomial logistic regression modeling while strictly preventing post-booking data leakage.

Key Business Findings

• Strong Model Performance: Achieved 90.95% overall accuracy (1,125 / 1,237 listings classified correctly) and an ROC-AUC score of 0.944, reducing deviance from 1114.15 (Null) to 533.32 (Residual).

• Top Drivers Increasing Demand (p < 0.001):

	• Superhost Status (+1.94): Being a Superhost is one of the strongest positive predictors of selling out.
	
	• Host Response Rate (+0.27): Faster host responsiveness significantly increases booking demand.
	
	• Photo Count (+0.16) & Amenities Count (+0.12): Listings with richer photo galleries and more amenities attract significantly higher occupancy.
	
• Top Drivers Decreasing Demand (p < 0.01):

	• Distance to City Center (-0.20): Listings farther from central New York see lower booking demand.
	
	• Nightly Price (-0.023) & Cleaning Fee (-0.028): Higher nightly rates and cleaning fees deter bookings; high-demand listings have a lower median price (~$95/night vs. ~$105/night).

Methodology & Workflow

1. Data Understanding & Cleaning: Audited 10,000 global records (0 NAs), encoded categorical variables as factors, and scoped the dataset to New York (n = 1,237) to analyze a single, consistent U.S. housing market.
   
2. Exploratory Data Analysis (EDA): Visualized nightly price distributions ($50 intervals), pricing tiers across property types (Entire home, Hotel room, Private room, Shared room), and price differences by demand level.
   
3. Feature Engineering & Leakage Prevention: Created price_per_guest (price_per_night_usd / guest_capacity) and total_rooms (bedrooms + bathrooms). Excluded post-booking outcome columns (occupancy_rate_pct, annual_revenue_usd, review_score, reviews_count) to prevent data leakage.
   
4. Modeling & Cross-Validation: Fitted a binomial logistic regression classifier (glm) validated with 5-fold cross-validation.
   
5. Evaluation: Assessed classification performance using a Confusion Matrix (989 TN, 136 TP, 42 FP, 70 FN), Accuracy (90.95%), and ROC-AUC Curve (0.944) via pROC.

Repository Contents

• nyc_airbnb_demand_classification.ipynb — Complete R notebook containing EDA visualizations, feature engineering, 5-fold cross-validation, regression outputs, confusion matrix, ROC-AUC curve, and conclusions.

• stay_listings.csv — Source dataset.

Tools & Libraries

• Language: R

• Environment: Google Colab

• Libraries & Functions: pROC, glm(), predict(), roc(), hist(), boxplot(), table()
