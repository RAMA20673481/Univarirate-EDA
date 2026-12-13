Common 12-mark answer for all five questions
Use this as your main answer. Replace the dataset and selected variable according to the
question.
:::writing{variant="document" id="64182"}
# Univariate Exploratory Data Analysis (EDA)
## Introduction
Univariate Analysis is the process of analyzing **one variable at a time** to understand
its characteristics, distribution, central tendency, variability and outliers.
It helps identify patterns, unusual values and data quality problems. It is useful in
business, education, healthcare and financial analysis.
## Step 1: Data Collection
First, collect the required dataset from the appropriate source.
Examples:
- Employee dataset – Salary
- E-commerce dataset – Purchase Amount
- Educational dataset – Student Marks
- Financial dataset – Annual Income
Select one numerical variable for univariate analysis.
## Step 2: Data Preprocessing
Data preprocessing is performed to make the dataset clean and reliable.
**a) Handle Missing Values**
Replace missing values using the median or remove incomplete records.
Example:
Salary = 35000, 42000, NULL, 60000
After replacing the missing value:
Salary = 35000, 42000, 40000, 60000
The median is preferred when data contains outliers.
**b) Remove Duplicate Records**
Remove repeated records to avoid incorrect statistical results.
**c) Detect Outliers**
Outliers are unusually high or low values in a dataset.
Example:
35000, 38000, 40000, 42000, 250000
Here, ₹2,50,000 may be an outlier.
Outliers can be detected using the **Box Plot and IQR method**.
**d) Verify Data Types**
Ensure that the selected variable is stored in numerical format.
## Step 3: Descriptive Statistics
Descriptive statistics summarize the important characteristics of the data.
**A. Measures of Central Tendency**
1. **Mean:** Average of all values.
2. **Median:** Middle value after arranging the data.
3. **Mode:** Most frequently occurring value.
Example:
Data = 10, 20, 30, 40, 50
Mean = 30
Median = 30
Mode = No repeated value.
**B. Measures of Dispersion**
1. **Range:** Difference between maximum and minimum values.
2. **Variance:** Measures the average squared deviation from the mean.
3. **Standard Deviation:** Measures how far values are spread around the mean.
4. **Interquartile Range (IQR):** Measures the spread of the middle 50% of data.
Formula:
Range = Maximum − Minimum
IQR = Q3 − Q1
These measures help understand the variability of the dataset.
## Step 4: Graphical Visualization
Graphs help understand the distribution and identify unusual values.
**a) Histogram**
- Shows the frequency distribution of numerical data.
- Identifies the common value ranges.
- Helps detect skewness.
**b) Box Plot**
- Displays median and quartiles.
- Identifies outliers.
- Shows the spread of data.
**c) Density Plot**
- Shows the smooth distribution of numerical values.
- Helps understand whether the distribution is normal or skewed.
## Step 5: Scaling
Scaling converts numerical values into a fixed range, usually between 0 and 1.
**Min-Max Scaling Formula:**
X' = (X − Xmin) / (Xmax − Xmin)
Example:
Minimum = 30,000
Maximum = 90,000
Salary = 60,000
Scaled Value = (60,000 − 30,000) / (90,000 − 30,000)
Scaled Value = 0.5
**Uses:**
- Brings values into a common range.
- Prevents large values from dominating.
- Improves distance-based algorithms such as KNN and K-Means.
## Step 6: Standardization
Standardization transforms data so that its **mean becomes 0 and standard deviation
becomes 1**.
Formula:
Z = (X − μ) / σ
Where:
- X = Individual value
- μ = Mean
- σ = Standard deviation
Example:
Value = 80
Mean = 70
Standard Deviation = 10
Z = (80 − 70) / 10 = 1
Therefore, the value is one standard deviation above the mean.
**Uses:**
- Brings data to a common scale.
- Helps compare numerical values.
- Useful in machine learning algorithms such as Logistic Regression, SVM and PCA.
## Step 7: Interpretation of Results
After completing the analysis:
- The histogram shows the distribution of the selected variable.
- The median represents the typical value, especially when outliers exist.
- The box plot identifies unusually high or low values.
- Standard deviation indicates the variation in the dataset.
- Scaling prepares data for machine learning algorithms.
- Standardization helps compare numerical variables.
- The results support better decision-making.
## Step 8: Advantages of Univariate Analysis
- Understands the distribution of data.
- Identifies missing values and outliers.
- Summarizes data using statistical measures.
- Measures variability in the dataset.
- Improves data quality before modelling.
- Supports better decision-making.
## Conclusion
Univariate Exploratory Data Analysis provides a clear understanding of a single variable
through data preprocessing, descriptive statistics, graphical visualization, scaling and
standardization. It helps identify data patterns, detect outliers, measure variability and
prepare clean data for further analysis. Therefore, it supports accurate interpretation
and effective decision-making.
