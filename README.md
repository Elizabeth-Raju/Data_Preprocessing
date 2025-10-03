# Data Preprocessing Project

## Objective  
This project builds a **data preprocessing** to clean and prepare raw data for machine learning. It handles missing values, outliers, duplicates, and categorical encoding, and applies feature scaling.


## Steps  

1. **Data Exploration**  
   - Check dataset shape, column names, data types  
   - Print unique values and counts  
   - Summary statistics  

2. **Data Cleaning**  
   - Replace invalid values (e.g., Age=0 → NaN)  
   - Handle missing values (median for numeric, most frequent for categorical)  
   - Remove duplicates  
   - Detect outliers with IQR  

3. **Data Analysis**  
   - Filter rows (`Age > 40`, `Salary < 5000`) and plot Age vs Salary  
   - Count number of people per Place (bar chart with labels)  

4. **Data Encoding**  
   - Label Encoding → `company`  
   - One-Hot Encoding → `place`  
   - Ordinal Encoding → `country`  

5. **Feature Scaling**  
   - StandardScaler (mean=0, std=1)  
   - MinMaxScaler (range 0–1)  


## Output  
- Cleaned dataset (`cleaned_dataset.csv`)  
- Scatter plot (Age vs Salary)  
- Bar chart (Place count)  
- Encoded and scaled dataset  