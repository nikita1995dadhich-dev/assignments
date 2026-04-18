---------------------------------Task 1----------------------------

Label Column:           repeat_purchase_flag

    This is the target variable because it shows whether the customer made a repeat purchase within 30 days.

Data Leakage Column:    discount_used_on_repeat_order

    This column contains information about the repeat purchase itself, so using it would introduce data leakage and make the model unrealistic.

Feature Columns :       order_count_last_90d
                        avg_order_value
                        days_since_last_order

    These features are based on the customer’s past behavior and are available before the prediction is made, so they are safe to use for training the model.

Exclude column  :       customer_id

    This is just a unique identifier and does not provide meaningful information for prediction.




---------------------------------Task 2----------------------------


Step 1:     Data Cleaning and Preprocessing

    * Before training a model, it is important to check for missing values, outliers, and incorrect data types.
    * Clean data ensures that the model learns accurate patterns instead of noise or errors.

Step 2:     Exploratory Data Analysis (EDA)

    * EDA helps in understanding the relationships between features and the target variable.
    * It allows us to identify important features, trends, and potential issues before applying complex models