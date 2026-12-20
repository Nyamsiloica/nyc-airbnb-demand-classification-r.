New York Airbnb High-Demand Classification — Multi-Model Comparison (R)


Project Overview


This end-to-end data science project analyzes short-term rental listings in New York City (n = 1,237) to identify what drives top-tier booking demand (high_demand, defined as top-25% occupancy). Using R in Google Colab, I conducted data cleaning, exploratory data analysis (EDA), domain-specific feature engineering, 5-fold cross-validation, and a multi-model classification benchmark (Logistic Regression, Random Forest, XGBoost, and Decision Tree) while strictly preventing post-booking data leakage.


Model Performance Comparison (80/20 Train-Test Split, n = 248)


To ensure an unbiased evaluation, four binary classification models were evaluated on the 20% unseen New York test set using ggplot2 confusion matrix heatmaps, test accuracy, and ROC-AUC curves (pROC):


Model	Test Accuracy	ROC-AUC Score	True Positives (TP)	False Negatives (FN)	False Positives (FP)	Verdict

Logistic Regression

	87.90% (218/248)	0.925	25	22	8	Best Overall Model
	
Random Forest

	87.90% (218/248)	0.914	22	25	5	Strong runner-up; fewest false alarms


XGBoost

	87.50% (217/248)	0.911	24	23	8	Solid gradient-boosted performance
	
Decision Tree

	83.87% (208/248)	0.785	25	22	18	Weakest; higher false-positive errors


Model Performance Comparison (80/20 Train-Test Split, n = 248)Export to Sheets

Key Business Findings


• Winning Model: Logistic Regression outperformed tree-based models on unseen test data with an ROC-AUC of 0.925 and 87.90% accuracy, reducing deviance from 1114.15 (Null) to 533.32 (Residual).

• Top Drivers Increasing Demand (p < 0.001):

	• Superhost Status (+1.94): Being a Superhost is one of the strongest positive predictors of selling out.
	
	• Host Response Rate (+0.27): Faster host responsiveness significantly increases booking demand.
	
	• Photo Count (+0.16) & Amenities Count (+0.12): Listings with richer photo galleries and more amenities attract significantly higher occupancy.
	
• Top Drivers Decreasing Demand (p < 0.01):

	• Distance to City Center (-0.20): Listings farther from central New York see lower booking demand.
	
	• Nightly Price (-0.023) & Cleaning Fee (-0.028): Higher nightly rates and cleaning fees deter bookings; high-demand listings have a lower median price (~$95/night vs. ~$105/night).


Methodology & Workflow

1. Data Understanding & Scoping: Audited 10,000 global records (0 NAs, 0 duplicates) and scoped the dataset to New York (n = 1,237) to analyze a single, consistent U.S. rental market.
   
2. Exploratory Data Analysis (EDA): Visualized nightly price distributions ($50 intervals), pricing tiers across property types (Entire home, Hotel room, Private room, Shared room), and price differences by demand level.

   
3. Feature Engineering & Leakage Prevention: Engineered price_per_guest (price_per_night_usd / guest_capacity) and total_rooms (bedrooms + bathrooms). Excluded post-booking outcome metrics (occupancy_rate_pct, annual_revenue_usd, review_score, reviews_count) to prevent data leakage.

   
4. Modeling & Cross-Validation: Fitted a binomial logistic regression classifier (glm) validated with 5-fold cross-validation, followed by an 80/20 train-test benchmark against rpart, randomForest, and xgboost.

   
6. Evaluation: Visualized confusion matrices as ggplot2 heatmaps and compared multi-model ROC-AUC curves via pROC.


Repository Contents


• nyc_airbnb_demand_classification.ipynb — Complete R notebook containing EDA visualizations, feature engineering, 5-fold cross-validation, 4-model comparison heatmaps, ROC-AUC curves, and conclusions.

• stay_listings.csv — Source dataset.


Tools & Libraries


• Language: R

• Environment: Google Colab

• Libraries & Functions: ggplot2, pROC, rpart, randomForest, xgboost, glm(), roc()
