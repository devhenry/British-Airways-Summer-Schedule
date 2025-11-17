# British-Airways-Summer-Schedule
To predict the availability of a seat in economy class using a Random Forest algorithm


## Summary:

### Q&A

**1. What are the overall performance findings of the Random Forest model?**
The Random Forest classifier demonstrated exceptionally high performance in predicting "high economy seat capacity" on the test set, achieving an accuracy of 0.9980. The model also showed strong precision (0.9959), perfect recall (1.0000), and an F1-score of 0.9980.

**2. What are the key features that significantly impact the prediction of 'high economy seat capacity'?**
The most influential feature by a significant margin is `BUSINESS_CLASS_SEATS`, with an importance score of approximately 0.3775. Other top influential features include `HAUL_SHORT` (0.0550), `ARRIVAL_REGION_Europe` (0.0388), `ARRIVAL_REGION_North America` (0.0375), and `AIRCRAFT_TYPE_B777` (0.0357).

### Data Analysis Key Findings

*   A binary target variable, `is_high_economy_seat_capacity`, was successfully created, indicating if a flight's economy seat count was above the median.
*   Feature engineering involved extracting month and day-of-week from `FLIGHT_DATE` and one-hot encoding all categorical variables, resulting in an expanded feature set of 7096 features.
*   The dataset was split into training (80%) and testing (20%) sets, with `X_train` having a shape of (8000, 7096) and `X_test` (2000, 7096).
*   The Random Forest Classifier achieved an accuracy of 0.9980, precision of 0.9959, recall of 1.0000, and an F1-score of 0.9980 on the test set, indicating a highly effective predictive model.
*   `BUSINESS_CLASS_SEATS` was identified as the most significant predictor with an importance score of approximately 0.3775, suggesting a strong correlation between the number of business class seats and high economy seat capacity.
*   Other important features include flight haul type (`HAUL_SHORT` - 0.0550), arrival regions (`ARRIVAL_REGION_Europe` - 0.0388, `ARRIVAL_REGION_North America` - 0.0375), and specific aircraft types (`AIRCRAFT_TYPE_B777` - 0.0357).

### Insights or Next Steps

*   The strong predictive power of `BUSINESS_CLASS_SEATS` suggests that flight configurations or aircraft types that offer more business class seats also tend to have higher economy seat capacity. This could indicate specific aircraft models or routes where higher overall capacity is utilized.
*   Further investigation could involve analyzing the correlation between `BUSINESS_CLASS_SEATS` and `ECONOMY_SEATS` directly, and potentially exploring non-linear relationships or interactions between `BUSINESS_CLASS_SEATS` and other top features.
