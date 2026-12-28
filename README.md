# Python-Based EDA Using Pandas

## 1. Introduction

Pandas is a Python library used for data manipulation and analysis. It helps to import, clean, transform and analyse datasets.

Pandas provides functions such as `read_csv()`, `merge()`, `groupby()` and `pivot_table()` to perform data analysis.

**Example:** A college wants to analyse student academic performance by collecting data from different departments.

## 2. Import Required Libraries

First, import Pandas and Matplotlib libraries.

```python
import pandas as pd
import matplotlib.pyplot as plt
```

- Pandas – Used for data handling and analysis.
- Matplotlib – Used for creating graphs.

## 3. Create Student Datasets

Consider two datasets containing student details and attendance details.

**Dataset 1 – Student Details**

| Student_ID | Name | Department | Marks |
|---|---|---|---:|
| 101 | Arun | EEE | 85 |
| 102 | Ravi | ECE | 95 |
| 103 | Sam | ECE | 75 |
| 104 | Kumar | CSE | 80 |
| 105 | Vijay | CSE | 97 |

**Dataset 2 – Attendance Details**

| Student_ID | Semester | Attendance |
|---|---:|---:|
| 101 | 5 | 65 |
| 102 | 5 | 75 |
| 103 | 5 | 61 |
| 104 | 5 | 87 |
| 105 | 5 | 90 |

**Python Code:**

```python
data1 = pd.DataFrame({
    'Student_ID': [101, 102, 103, 104, 105],
    'Name': ['Arun', 'Ravi', 'Sam', 'Kumar', 'Vijay'],
    'Department': ['EEE', 'ECE', 'ECE', 'CSE', 'CSE'],
    'Marks': [85, 95, 75, 80, 97]
})

data2 = pd.DataFrame({
    'Student_ID': [101, 102, 103, 104, 105],
    'Semester': [5, 5, 5, 5, 5],
    'Attendance': [65, 75, 61, 87, 90]
})
```

## 4. Understanding the Dataset

Use the following functions to understand the dataset.

```python
print(data1.head())
print(data1.info())
print(data1.describe())
```

**Explanation:**

- `head()` – Displays the first five records.
- `info()` – Displays column names and data types.
- `describe()` – Displays mean, minimum and maximum values.

## 5. Handling Missing Values

Missing values occur when some information is not available in the dataset.

**Python Code:**

```python
print(data1.isnull().sum())
```

To fill missing marks using the average:

```python
data1['Marks'] = data1['Marks'].fillna(
    data1['Marks'].mean()
)
```

To remove missing records:

```python
data1 = data1.dropna()
```

**Explanation:** `fillna()` fills missing values, while `dropna()` removes rows containing missing values.

## 6. Removing Duplicate Records

Duplicate records contain repeated information.

```python
data1 = data1.drop_duplicates()
```

**Explanation:** This removes repeated student records and improves data quality.

## 7. Combining Datasets Using Merge

Merge is used to combine two datasets using a common column.

Here, both datasets contain Student_ID.

```python
data = pd.merge(
    data1, data2,
    on='Student_ID'
)

print(data)
```

**Result:** Student details and attendance details are combined into one dataset.

## 8. Hierarchical Indexing

Hierarchical indexing allows data to be organized using multiple index levels.

```python
data = data.set_index(
    ['Department', 'Semester']
)

print(data)
```

**Example:**

- Level 1 – Department
- Level 2 – Semester

**Advantages:**

1. Organizes large datasets.
2. Helps access department-wise records.
3. Makes data analysis easier.

## 9. Grouping and Aggregation

Grouping and aggregation are used to summarize data based on categories.

**Python Code:**

```python
result = data.groupby('Department').agg({
    'Marks': 'mean',
    'Attendance': 'mean'
})

print(result)
```

**Example Output:**

| Department | Average Marks | Average Attendance |
|---|---:|---:|
| CSE | 88.5 | 88.5 |
| ECE | 85.0 | 68.0 |
| EEE | 85.0 | 65.0 |

**Explanation:**

- `groupby()` – Groups records by department.
- `mean()` – Calculates average values.
- `max()` – Finds the highest value.
- `count()` – Counts the records.

## 10. Creating a Pivot Table

A pivot table summarizes data using rows and columns.

**Python Code:**

```python
pivot = pd.pivot_table(
    data.reset_index(),
    values='Marks',
    index='Department',
    columns='Semester',
    aggfunc='mean'
)

print(pivot)
```

**Example Output:**

| Department | Semester 5 |
|---|---:|
| CSE | 88.5 |
| ECE | 85.0 |
| EEE | 85.0 |

**Advantages:**

1. Summarizes large datasets.
2. Compares different departments.
3. Provides semester-wise reports.
4. Supports better decision-making.

## 11. Data Visualization

Visualization represents data using graphs.

**A. Bar Chart**

Used to compare average marks between departments.

```python
result['Marks'].plot(kind='bar')

plt.title('Average Marks by Department')
plt.xlabel('Department')
plt.ylabel('Marks')
plt.show()
```

**B. Pie Chart**

Used to show the number of students in each department.

```python
data.reset_index()['Department'].value_counts().plot(kind='pie')

plt.show()
```

**C. Histogram**

Used to show the distribution of student marks.

```python
data['Marks'].plot(kind='hist')

plt.title('Student Marks Distribution')
plt.show()
```

**Purpose:**

- Bar Chart – Department-wise comparison.
- Pie Chart – Student distribution.
- Histogram – Distribution of marks.

## 12. Reporting and Conclusion

After completing the analysis, prepare a report using tables and graphs.

**Findings:**

1. Identifies the department with the highest average marks.
2. Compares attendance between departments.
3. Shows student performance clearly.
4. Helps identify areas requiring academic improvement.

**Conclusion:**

Pandas provides an efficient way to perform Exploratory Data Analysis. Functions such as `merge()`, `groupby()`, hierarchical indexing and `pivot_table()` help combine, organize and summarize data. Matplotlib provides graphical summaries. These techniques help colleges analyse student performance and make better academic decisions.


# Role of Pivot Tables in Exploratory Data Analysis

## 1. Introduction

A Pivot Table is a powerful data summarization tool in Pandas. It organizes and analyses large datasets by grouping data across multiple categories.

It helps to summarize data, compare different categories and make better decisions.

**Example:** A company wants to analyse employee salaries based on department and region.

## 2. What is a Pivot Table?

A Pivot Table summarizes data by arranging values into rows, columns and aggregated values.

**Syntax:**

```python
import pandas as pd

pd.pivot_table(
    data,
    values="Salary",
    index="Department",
    columns="Region",
    aggfunc="mean"
)
```

**Explanation:**

- `values` – Column to calculate.
- `index` – Data arranged in rows.
- `columns` – Data arranged in columns.
- `aggfunc` – Calculation such as mean, sum or count.

## 3. Example – Employee Salary Dataset

Consider the following employee dataset.

| Employee | Department | Region | Salary |
|---|---|---|---:|
| John | HR | North | 40000 |
| Priya | IT | South | 60000 |
| Rahul | IT | North | 55000 |
| Anita | HR | South | 45000 |
| Karan | Sales | North | 50000 |

The company wants to compare average salaries department-wise and region-wise.

**Python Code:**

```python
import pandas as pd

df = pd.DataFrame({
    "Employee": ["John", "Priya", "Rahul", "Anita", "Karan"],
    "Department": ["HR", "IT", "IT", "HR", "Sales"],
    "Region": ["North", "South", "North", "South", "North"],
    "Salary": [40000, 60000, 55000, 45000, 50000]
})

pivot = df.pivot_table(
    values="Salary",
    index="Department",
    columns="Region",
    aggfunc="mean"
)

print(pivot)
```

**Output:**

| Department | North | South |
|---|---:|---:|
| HR | 40000 | 45000 |
| IT | 55000 | 60000 |
| Sales | 50000 | — |

**Interpretation:**

- HR average salary is ₹40,000 in North and ₹45,000 in South.
- IT average salary is ₹55,000 in North and ₹60,000 in South.
- Sales has ₹50,000 average salary in North.

The table clearly compares average salaries across departments and regions.

## 4. Role of Pivot Tables in EDA

Pivot Tables play an important role in Exploratory Data Analysis.

1. **Summarization:** Summarizes large datasets quickly.
2. **Comparison:** Compares multiple variables simultaneously.
3. **Pattern Identification:** Helps identify trends and patterns.
4. **Multidimensional Analysis:** Analyses data using different categories.
5. **Easy Reporting:** Simplifies complex business reports.
6. **Visualization:** Improves data interpretation.

## 5. Multidimensional Data Summarization

Unlike simple grouping, Pivot Tables summarize data across multiple dimensions.

**Example:**

Employee salary can be analysed using:

- Rows → Department
- Columns → Region
- Values → Average Salary

A single Pivot Table can answer the following questions:

1. Which department has the highest average salary?
2. Which region has the highest salary?
3. Which department performs best in each region?

This makes analysis faster and more meaningful.

## 6. Pivot Tables vs Conventional Aggregation

Conventional aggregation is commonly performed using the `groupby()` function in Pandas.

| Feature | Pivot Table | Conventional Aggregation |
|---|---|---|
| Output | Rows and columns (matrix) | Series or grouped table |
| Dimensions | Multiple dimensions | Usually fewer dimensions |
| Readability | Easy to understand | Less visual |
| Aggregation | Supports multiple functions | Supports aggregation functions |
| Decision-making | Better business reporting | Mainly statistical summaries |
| Flexibility | Highly flexible | Comparatively less flexible for cross-tabular summaries |

**Example of Conventional Aggregation:**

```python
result = df.groupby("Department")["Salary"].mean()

print(result)
```

**Explanation:** It calculates only the average salary for each department.

**Example of Pivot Table:**

```python
pivot = df.pivot_table(
    values="Salary",
    index="Department",
    columns="Region",
    aggfunc="mean"
)

print(pivot)
```

**Explanation:** It calculates average salary for each department and region together.

Therefore, Pivot Tables provide a clearer multidimensional comparison.

## 7. Advantages of Pivot Tables

1. Summarizes large datasets efficiently.
2. Supports multidimensional analysis.
3. Makes comparison across categories easy.
4. Supports multiple aggregation functions such as sum, mean, count, max and min.
5. Useful for dashboards and business reports.
6. Improves decision-making.

## 8. Workflow Diagram

Employee Dataset  
↓  
`pivot_table()`  
↓  
Rows → Department  
Columns → Region  
Values → Salary  
↓  
Summary Report  
↓  
Business Decision-Making

## 9. Business Applications

- Department-wise salary analysis.
- Region-wise sales reports.
- Product performance analysis.
- Customer purchase analysis.
- HR and payroll reporting.
- Financial dashboards.

## Conclusion

Pivot Tables are effective tools in Exploratory Data Analysis because they summarize large datasets into meaningful reports. They support multidimensional analysis by organizing data into rows, columns and aggregated values. Compared with conventional aggregation methods such as `groupby()`, Pivot Tables provide better readability and easier comparison across categories. Hence, they are widely used in business intelligence, finance, marketing and human resource analytics.
