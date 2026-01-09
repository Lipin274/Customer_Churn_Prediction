# Customer Churn Prediction

## Objective
Predict which customers are likely to churn (leave the company) using historical customer data. This helps businesses identify at-risk customers and take action to retain them.

## Dataset
- Source: Customer Churn dataset (Excel file included)  
- Total customers: 7043  
- Total columns: 20 (19 features + 1 target)  
- Features include: demographics, services subscribed, contract type, payment method, monthly & total charges, and tenure.  
- Target column: `Churn` (0 = No, 1 = Yes)

## Steps Performed

1. **Data Cleaning & Preprocessing**
   - Checked for missing values and fixed data types  
   - Removed unnecessary columns (Customer ID, location info)  
   - Converted `Total Charges` to numeric  

2. **Feature Encoding**
   - Converted categorical features (Yes/No, Contract types, etc.) into numeric using One-Hot Encoding  

3. **Train-Test Split**
   - Split dataset into 80% training, 20% testing  

4. **Model Training**
   - Trained a **Decision Tree Classifier** to predict churn  
   - Model trained on numeric features  

5. **Evaluation**
   - Used **accuracy score**, **confusion matrix**, and **classification report** to evaluate performance  

6. **Predictions**
   - Predicted churn for test data and new customer examples  
   - Converted output to human-readable `Yes/No` format  

7. **Visualization**
   - Optional: count plots of churn distribution for insights  

## Libraries Used
- pandas  
- numpy  
- scikit-learn  
- matplotlib / seaborn (optional for visualization)  

## How to Use
1. Load the dataset (`Customer_Churn_Cleaned.csv`) in Python or Google Colab  
2. Run the preprocessing steps to encode categorical features  
3. Train the Decision Tree model on the training data  
4. Predict churn on test data or new customer entries  
5. View predictions in `Yes` / `No` format  

## GitHub Notebook
All code and results are included in `Customer_Churn_Prediction.ipynb`. You can run the notebook directly on Google Colab.

---
