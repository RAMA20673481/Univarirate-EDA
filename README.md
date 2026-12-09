# Univarirate-EDA

Common 12-mark answer – Univariate EDA
:::writing{variant="document" id="83519"}
# Univariate Exploratory Data Analysis (EDA) – Common Answer

### 1. Introduction and Objective

**Univariate Analysis** means analyzing **one variable at a time** to understand its distribution, average and variation.

It is used in different fields:
- Education – Student Marks
- Banking – Customer Income
- E-commerce – Sales Amount
- Human Resources – Employee Salary

**Objectives:**
- Understand data distribution.
- Identify missing values and outliers.
- Measure average and variation.
- Find patterns and support better decisions.

### 2. Data Collection and Preprocessing

First, collect the required dataset and select the important numerical variable.

**Preprocessing steps:**
- Import data using `read_csv()`.
- Check missing values using `isnull()`.
- Handle missing values using `fillna()`.
- Remove duplicates using `drop_duplicates()`.
- Convert values into the correct numerical format.

**Python Code:**
```python
import pandas as pd

df = pd.read_csv("data.csv")

print(df.isnull().sum())

df.drop_duplicates(inplace=True)

df["Value"] = df["Value"].fillna(
    df["Value"].median()
)
```

**Justification:** Preprocessing improves data quality and makes the analysis more accurate.

### 3. Numerical Summaries

Numerical summaries help understand the data using statistical measures.

**Important measures:**
- **Mean:** Average value.
- **Median:** Middle value.
- **Mode:** Most repeated value.
- **Range:** Difference between maximum and minimum.
- **Standard Deviation:** Measures data variation.
- **IQR:** Measures the spread of the middle 50% of values.

**Python Code:**
```python
print(df["Value"].describe())
print("Mean:", df["Value"].mean())
print("Median:", df["Value"].median())
print("Mode:", df["Value"].mode())
print("IQR:", df["Value"].quantile(0.75) -
      df["Value"].quantile(0.25))
```

**Justification:** These measures help understand the average, spread and distribution of the data. Median and IQR are especially useful when outliers are present.

### 4. Graphical Visualization

Graphs help understand data patterns easily.

**Important visualizations:**

- **Histogram:** Shows the frequency and distribution of values.
- **Box Plot:** Shows median, quartiles and outliers.
- **Density Plot:** Shows the shape of the data distribution.

**Python Code:**
```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.hist(df["Value"], bins=10)
plt.show()

sns.boxplot(x=df["Value"])
plt.show()

sns.kdeplot(df["Value"])
plt.show()
```

**Justification:** Graphs make it easier to identify patterns, skewness, data spread and extreme values.

### 5. Outlier Detection

**Outliers** are unusually high or low values compared with other observations.

The **IQR method** is used to identify outliers.

- Q1 = First Quartile
- Q3 = Third Quartile
- IQR = Q3 − Q1
- Lower Limit = Q1 − 1.5 × IQR
- Upper Limit = Q3 + 1.5 × IQR

Values outside these limits are considered potential outliers.

**Python Code:**
```python
Q1 = df["Value"].quantile(0.25)
Q3 = df["Value"].quantile(0.75)

IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

outliers = df[
    (df["Value"] < lower) |
    (df["Value"] > upper)
]

print(outliers)
```

**Justification:** Outlier detection helps identify unusual values. Genuine outliers should not be removed without proper investigation.

### 6. Scaling and Standardization

**A. Scaling**
- Converts values into a common range, usually 0 to 1.
- Uses `MinMaxScaler()`.
- Useful for preparing data for machine learning.

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()

df["Scaled_Value"] = scaler.fit_transform(
    df[["Value"]]
)
```

**B. Standardization**
- Converts values into a scale with mean 0 and standard deviation 1.
- Uses `StandardScaler()`.
- Helps compare values based on their distance from the average.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()

df["Standard_Value"] = scaler.fit_transform(
    df[["Value"]]
)
```

**Justification:** Scaling and standardization bring numerical data to comparable scales. However, extreme outliers can affect both methods.

### 7. Interpretation and Decision-Making

After analysis, interpret the results:

- **High Mean:** Indicates a higher average value.
- **Mean greater than Median:** May indicate right-skewed data.
- **High Standard Deviation:** Indicates greater variation.
- **Box Plot:** Helps identify outliers.
- **Histogram:** Shows the distribution pattern.
- **High IQR:** Indicates greater spread in the middle 50% of values.

**Inequality Measure (when required):**

The **Gini Coefficient** measures inequality in a distribution. A higher Gini value indicates greater inequality. It is particularly useful for income and purchasing distribution analysis.

**Applications:**
- Education: Identify students who need additional support.
- Banking: Understand customer income and design suitable financial products.
- E-commerce: Identify customer purchasing patterns.
- HR: Understand salary differences and improve salary planning.

### Conclusion

Univariate EDA provides a systematic way to analyze data using **preprocessing, numerical summaries, graphical visualization, outlier detection, scaling and standardization**. It helps identify patterns, variations and unusual values, supporting better decision-making.
:::What is common and what should you change?
Topic	Common in the answers?	What to write
Introduction and objectives	Yes	Definition and purpose of Univariate EDA
Data preprocessing	Yes	Missing values, duplicates and data cleaning
Numerical summaries	Yes	Mean, Median, Mode, SD, Range and IQR
Graphical visualization	Yes	Histogram, Box Plot and Density Plot
Outlier detection	Important	IQR method and Box Plot
Scaling	When asked	MinMaxScaler
Standardization	When asked	StandardScaler
Inequality	Special requirement	Gini Coefficient, quartiles and percentiles
Interpretation	Yes	Explain results according to the dataset


How to adapt the common answer to each question
Dataset mentioned	Replace Value with	Add this interpretation
Employee dataset	Salary	Salary differences and compensation planning
Financial dataset	Customer Income	Income inequality and financial products
E-commerce dataset	Purchase Amount	Customer spending patterns and inequality
Educational dataset	Marks	Student performance and additional coaching


Important exam strategy: Prepare the seven sections in the common answer. In the exam, read the question carefully and give extra importance to the special requirement:
- If it mentions outliers → Explain IQR and Box Plot.
- If it mentions inequality → Explain Gini Coefficient.
- If it mentions scaling and standardization → Include both methods and code.
- If it mentions decision-making → Give examples related to the dataset.
(Best preparation strategy) Learn this one common structure, then change the dataset name, variable name and final applications according to the question. This will help you write a relevant answer rather than copying unrelated content.

One important note: I can identify the shared Univariate EDA structure from our previous answers, but I don't have the exact full wording of all five numbered questions visible now. If you share those five questions together, I can verify the overlap question by question and make sure no important requirement is missed.

Memory trick: I → P → N → G → O → S → I

Introduction → Preprocessing → Numerical → Graphs → Outliers → Scaling → Interpretation.
