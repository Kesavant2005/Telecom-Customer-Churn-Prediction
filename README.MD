\# 📞 Telecom Customer Churn Prediction



\## BUSINESS CASE

Customer churn is a major challenge in the telecom industry due to intense competition and low switching costs. Retaining existing customers is far more cost-effective than acquiring new ones. This project aims to predict whether a customer is likely to leave the telecom service, enabling proactive retention strategies and reducing revenue loss.



---



## CLIENT CONTEXT (SIMULATED BUSINESS REQUIREMENT)

This project was developed based on a real-world telecom churn business requirement provided during an industry internship. 
The objective was to analyze customer behavior and build a machine learning solution to:

- Identify key variables influencing customer churn
- Predict churn risk using a binary classification approach
- Generate churn risk scores to support targeted retention campaigns
- Enable proactive customer engagement for high-risk customers

All client-specific identifiers, credentials, and proprietary details have been excluded to maintain confidentiality.



---



\## TASK

\### Binary Classification



\- \*\*Churn = 1\*\* → Customer leaves the service  

\- \*\*Churn = 0\*\* → Customer continues the service  



---



\## INTRODUCTION



Telecom companies generate large volumes of customer data related to service usage, billing, and customer interactions. Churn behavior is influenced by complex interactions rather than a single factor.



This project applies machine learning techniques to identify churn-prone customers using historical data, helping businesses take data-driven retention actions such as targeted offers and service improvements.



---



\## DOMAIN ANALYSIS



In the telecom domain, customer dissatisfaction may arise due to pricing, service quality issues, or frequent support interactions. Predicting churn allows telecom providers to intervene early and improve long-term customer relationships.



The dataset contains customer demographics, service plans, usage patterns, billing details, and customer service interaction data.



---



\## DATA FIELDS



\### 1. Customer Information

\- Account Length  

\- Area Code  



\### 2. Service Plan Details

\- International Plan  

\- Voice Mail Plan  

\- Number of Voice Mail Messages  



\### 3. Usage Metrics

\- Day, Evening, Night, and International Minutes  

\- Corresponding Call Counts  



\### 4. Billing Information

\- Day Charge, Evening Charge, Night Charge, International Charge  



\### 5. Customer Interaction

\- Customer Service Calls  



\### 6. Target Variable

\- \*\*Churn\*\* – Indicates whether the customer left (1) or stayed (0)



---



\## EXPLORATORY DATA ANALYSIS (EDA)



\### CATEGORICAL VARIABLES VS TARGET (CHURN)



\*\*Observations:\*\*

\- Customers with an \*\*International Plan\*\* show higher churn probability.

\- Higher \*\*customer service call frequency\*\* strongly correlates with churn.

\- Customers with a \*\*Voice Mail Plan\*\* tend to churn less frequently.



\### NUMERICAL VARIABLES VS TARGET (CHURN)



\*\*Observations:\*\*

\- Higher international usage is associated with increased churn.

\- Several numerical features contain outliers representing genuine high-usage customers.

\- Strong correlations exist between usage minutes and their corresponding charges, causing multicollinearity.

\- Individual features show weak correlation with churn, indicating churn is driven by feature interactions.



---



\## DATA PREPROCESSING AND FEATURE ENGINEERING



1\. \*\*Missing Values\*\*

&nbsp;  - No missing values present in the dataset.



2\. \*\*Categorical Encoding\*\*

&nbsp;  - Binary categorical variables were encoded into numerical format.



3\. \*\*Multicollinearity Handling\*\*

&nbsp;  - Charge variables were removed as they are directly derived from usage minutes.



4\. \*\*Class Imbalance Handling\*\*

&nbsp;  - The dataset showed severe class imbalance.

&nbsp;  - \*\*SMOTE\*\* was applied only on the training data to avoid data leakage.



5\. \*\*Feature Scaling\*\*

&nbsp;  - \*\*RobustScaler\*\* was used to handle outliers and real-world usage variability.



---



\## MODEL BUILDING



A structured pipeline was designed using a \*\*stratified train-test split\*\* to preserve class distribution.



\### MODELS IMPLEMENTED



1\. Logistic Regression  

2\. Support Vector Classifier (SVC) – tuned and untuned  

3\. Gaussian Naive Bayes  

4\. Decision Tree Classifier – tuned and untuned  

5\. Random Forest Classifier – tuned and untuned  

6\. Gradient Boosting Classifier – tuned and untuned  

7\. XGBoost Classifier – tuned and untuned  

8\. ANN / MLP Classifier – tuned and untuned  

9\. LightGBM Classifier – tuned and untuned  



\*\*Pipeline Flow:\*\*  

Train-Test Split → SMOTE → Robust Scaling → Model Training



---



\## MODEL EVALUATION



Models were evaluated using metrics suitable for imbalanced classification:



\- Accuracy  

\- Precision  

\- Recall  

\- F1-score  

\- ROC-AUC  

\- Cross-validation (mean F1-score)



Evaluation focused on churn-class performance and ROC-AUC, as identifying churn-prone customers is the primary business goal.



---



\## RESULTS \& INSIGHTS



\- The dataset exhibits \*\*severe class imbalance\*\*, making churn prediction challenging.

\- Ensemble models consistently outperformed linear and probabilistic models.

\- \*\*Gradient Boosting and LightGBM\*\* emerged as the strongest performers.

\- Tuned \*\*LightGBM\*\* achieved:

&nbsp; - Overall Accuracy ~94%

&nbsp; - Churn Recall ~69%

&nbsp; - ROC-AUC ~0.83

\- LightGBM demonstrated better generalization and stability across validation folds.



---



\## CONCLUSION



After extensive experimentation and evaluation, the \*\*LightGBM Classifier\*\* emerged as the most reliable and production-ready model for telecom customer churn prediction.



Despite advanced preprocessing and resampling techniques, churn prediction remains challenging due to inherent behavioral complexity and class imbalance. LightGBM achieved the best balance between accuracy, recall, stability, and generalization, making it suitable for real-world deployment.



---



\## LIMITATIONS AND FUTURE WORK



\*\*Limitations:\*\*

\- Severe class imbalance restricts maximum churn recall.

\- Limited availability of deep behavioral and complaint-level features.

\- Ensemble models have limited interpretability.



\*\*Future Improvements:\*\*

\- Integrate complaint history and billing issue data.

\- Apply explainability techniques such as \*\*SHAP\*\* or \*\*LIME\*\*.

\- Optimize prediction thresholds based on business cost.

\- Deploy the model using \*\*Flask\*\* or \*\*Streamlit\*\* for real-time predictions.



---



\## DEPLOYMENT AND BUSINESS INFERENCE



The final LightGBM model outputs churn probabilities instead of hard labels. Customers are segmented into \*\*Low\*\*, \*\*Medium\*\*, and \*\*High Risk\*\* groups using probability thresholds, enabling targeted and cost-effective retention strategies.



