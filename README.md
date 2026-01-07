# Customer-Churn-Analysis


Customer churn simply means that customers stop using a company’s services. In the telecommunications industry, where customers can easily switch to competitors, churn is a major challenge. Losing customers not only reduces revenue but also increases costs, since attracting new customers is usually more expensive than retaining existing ones.

The purpose of this project is to understand why customers leave a telecom company and how such churn can be reduced. Using the Telco Customer Churn dataset, this study explores customer behavior, identifies factors associated with churn, builds predictive models, and provides practical business recommendations that can help the company retain more customers.

The dataset used for this analysis contains information about customers of a telecommunications company. It includes customer demographics, the services they subscribed to, billing information, and whether or not they eventually churned.

Key variables in the dataset include gender, senior citizen status, contract type, tenure, payment method, monthly charges, total charges, and churn status. The target variable for this study is Churn, which indicates whether a customer left the company or not.

The dataset contains a mix of numerical and categorical variables, which required proper data cleaning and preprocessing before analysis and modeling.

---

## 1. Exploratory Data Analysis (EDA)

### a. Churn vs Non-Churn Comparison

An initial comparison between churned and non-churned customers showed that although the majority of customers remained with the company, a considerable number still churned. This confirms that churn is a real and important business problem.

Further exploration showed that customers on month-to-month contracts and those with higher monthly charges were more likely to churn. This suggests that contract stability and pricing play important roles in customer retention.

### b. Usage, Tenure, and Engagement Patterns

Analysis of customer tenure revealed that customers who had spent less time with the company were more likely to churn. This indicates that the early stages of the customer lifecycle are critical and may require more attention.

In addition, customers who subscribed to fewer services tended to churn more often. This suggests that customers who are more engaged with multiple services are more likely to stay with the company.


## 2. Feature Engineering

To improve the predictive performance of the models, additional features were created from existing variables. These engineered features were designed to better capture customer behavior and engagement.

Customers were grouped into tenure categories to reflect how long they had stayed with the company. A service count variable was also created to measure customer engagement based on the number of services subscribed to. In addition, a high monthly charge indicator was introduced to capture customers who may be sensitive to pricing.


## 3. Churn Modeling and Evaluation

Two machine learning models were used to predict customer churn: Logistic Regression and Random Forest.

### a. Logistic Regression

Logistic Regression was used as a baseline model because it is simple and easy to interpret. The model estimates the probability that a customer will churn based on their characteristics and service usage.

The model was evaluated using a confusion matrix, precision, recall, F1-score, and ROC-AUC score. The results showed that the model was reasonably effective, particularly in identifying customers who were unlikely to churn.

### b. Random Forest Classifier

A Random Forest model was also trained to capture more complex relationships within the data. Unlike Logistic Regression, Random Forest can model non-linear patterns and interactions between variables.

The Random Forest model performed better overall, especially in identifying customers who actually churned. This makes it more suitable for churn prediction, where missing a churned customer can be costly.


## 4. Postdictive Analysis

Postdictive analysis was carried out by comparing the model’s predicted churn values with the actual churn outcomes.

The model performed well for customers with short tenure, high monthly charges, and month-to-month contracts. However, it struggled to correctly predict churn for some long-tenure customers. This suggests that factors such as customer satisfaction, service quality, or personal experiences, which are not captured in the dataset, may also influence churn.


## 5. Business Recommendations

Based on the findings from the analysis and modeling, the following recommendations are proposed:

1. Encourage customers on month-to-month contracts to switch to longer-term contracts by offering incentives or discounts.
2. Provide targeted promotions or bundled services for customers with high monthly charges.
3. Improve customer support services, especially technical support, to enhance customer experience.

The company should prioritize customers who have short tenure, are on month-to-month contracts, pay high monthly charges, and subscribe to few services. These customers are at the highest risk of churn and should be targeted with proactive retention strategies.

## 6. Narrative Explanation of the Code

The analysis started by loading the dataset and checking its structure to understand what information was available. During this process, missing values were discovered in the `TotalCharges` column. Instead of deleting these records, the missing values were handled using business logic by estimating total charges from monthly charges and customer tenure.

Next, categorical variables such as contract type and service subscriptions were converted into numerical form so that machine learning models could process them. The data was then split into training and testing sets to ensure that the model was evaluated on unseen customers.

Feature scaling was applied to prevent variables with large values from dominating the model. A Logistic Regression model was first trained as a baseline to estimate the probability of customer churn. Afterwards, a Random Forest model was used to capture more complex patterns in customer behavior.

Model performance was evaluated using confusion matrices, precision, recall, and ROC-AUC scores, with particular focus on recall for churned customers. Finally, predicted churn values were compared with actual churn outcomes to understand where the model performed well and where it struggled.

# Customer Churn Analysis Using Telco Dataset

