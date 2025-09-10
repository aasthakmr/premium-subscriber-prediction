# Premium Subscriber Prediction

This project predicts which free users of a music-based social platform are most likely to upgrade to premium subscriptions. The goal is to help the marketing team run more cost-effective campaigns by targeting high-likelihood adopters instead of all customers.

---

## Project Overview
- Business problem: Campaigns are currently sent to everyone, which wastes resources.
- Goal: Identify customers who are most likely to upgrade within 6 months of a campaign.
- Value: Reduce marketing costs, increase conversion rate, and improve ROI.

---

## Data and Methods
- Dataset: XYZData.csv (historical campaign data)
- Train/test split: 70% / 30%
- Class imbalance handled using oversampling (ROSE package)
- Feature selection: Information Gain to pick the top 10 predictors
- Models tested:
  - Decision Tree (with pruning)
  - Naive Bayes
  - Undersampled Decision Tree

---

## Results
- Decision Tree (oversampled data):
  - Recall: ~82%
  - AUC: ~0.73
- Naive Bayes (oversampled data):
  - Recall: ~24%
  - AUC: ~0.72
- Undersampled Decision Tree:
  - Recall: ~59%
  - AUC: ~0.72

Targeting the top 50% of customers by predicted probability captures about 88% of true adopters.

---

## Tools and Libraries
- Language: R
- Libraries: dplyr, caret, FSelectorRcpp, ROSE, rpart, rpart.plot, ggplot2, e1071

---

## How to Run
1. Clone this repo
2. Open RStudio
3. Install the required libraries:
   ```R
   install.packages(c("dplyr","caret","FSelectorRcpp","ROSE","rpart","rpart.plot","ggplot2","e1071"))
