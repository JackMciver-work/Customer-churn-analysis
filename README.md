Data analytics project completed for the DataCamp Data Analyst Certification. This project investigates customer churn at a fictional fitness platform (Fit.ly) using account, support ticket, and user activity data.

Objective:
  Identify the key drivers of customer churn and provide actionable recommendations to improve customer retention.

Tools & Methods:
  SQL for data cleaning and validation
  R for statistical analysis and visualization
  Chi-Square Tests
  Wilcoxon Rank Sum Test
  Linear Regression
  Exploratory Data Analysis (EDA)

Dataset:
  The analysis combines three data sources:
  Account information
  Customer support tickets
  User activity logs
After removing GDPR deletion requests, the final dataset contained 357 users, of whom 97 had churned (27.2%).

Key Findings:
  Churn is significantly associated with subscription plan type.
  Users who primarily read articles and watch videos were more likely to churn than users who actively track or share workouts.
  Churned users experienced substantially longer support resolution times (18.6 vs. 6.6 hours for retained users).
  Statistical testing confirmed that support resolution time is strongly associated with churn.
  Billing-related tickets appeared most frequently among churned customers.
  
Business Recommendation:
  The most impactful action is to reduce average support ticket resolution time.

KPI:
  Average Support Resolution Time
  Current average: ~10.3 hours

Additional recommendations:
  Improve engagement in passive content features.
  Investigate billing-related customer issues.
  Focus retention efforts on lower-tier subscribers.
