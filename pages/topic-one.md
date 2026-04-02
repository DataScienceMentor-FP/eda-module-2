# **Data Reshaping Concepts**
## **What is Data Reshaping?**

Data reshaping refers to the process of **transforming the structure or layout of a dataset** without changing the actual data values.

In real-world datasets, data is not always in the format required for analysis or modeling. Reshaping helps convert data into a **structured and analysis-friendly format**.

**Key Idea:**

* Same data → Different structure → Better usability

---
hideInToc: true
transition: fade
---

## **Why Data Reshaping is Important**

* Makes data suitable for **analysis and visualization**
* Required for **machine learning models**
* Helps follow **tidy data principles**
* Enables easier **aggregation and grouping**
* Improves **readability and maintainability**


---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

## **Wide vs Long Format**

### **1. Wide Format**

In wide format:

* Each variable is stored in **separate columns**
* Data spreads horizontally

### Example:

```python
import pandas as pd

df_wide = pd.DataFrame({
    "Name": ["Alice", "Bob"],
    "Math": [85, 90],
    "Science": [88, 92]
})

print(df_wide)
```

:: right ::

### **Output:**

```text
    Name  Math  Science
0  Alice    85       88
1    Bob    90       92
```

<br/>

### Characteristics:

* Easy for **human reading**
* Difficult for **analysis & aggregation**
* Not ideal for visualization libraries like seaborn

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

### **2. Long Format (Tidy Format)**

In long format:

* Data is stored in **key-value pairs**
* More rows, fewer columns

### Example:

```python
df_long = pd.DataFrame({
    "Name": ["Alice", "Alice", "Bob", "Bob"],
    "Subject": ["Math", "Science", "Math", "Science"],
    "Marks": [85, 88, 90, 92]
})

print(df_long)
```

:: right ::

### **Output:**

```text
    Name  Subject  Marks
0  Alice     Math     85
1  Alice  Science     88
2    Bob     Math     90
3    Bob  Science     92
```

<br/>

### Characteristics:

* Ideal for **data analysis**
* Works well with **groupby, aggregation**
* Preferred format for **visualization tools**


---
hideInToc: true
transition: fade
---


## **Wide vs Long (Comparison)**

| Feature       | Wide Format     | Long Format      |
| ------------- | --------------- | ---------------- |
| Structure     | Many columns    | Many rows        |
| Readability   | Easy for humans | Slightly complex |
| Analysis      | Hard            | Easy             |
| Visualization | Not ideal       | Ideal            |
| Storage       | Less rows       | More rows        |

---
hideInToc: true
---

## **Tidy Data Principles**

Tidy data is a standardized way of organizing datasets to make analysis, visualization, and modeling easier. The concept was popularized by **Hadley Wickham**, a key contributor to modern data science practices.

### **Core Rules of Tidy Data:**

* **Each variable forms a column** – every column should represent a single attribute (e.g., height, weight, age) and not combine multiple variables.

* **Each observation forms a row** – each row should capture one complete record or data point (e.g., one person, one day, one experiment).

* **Each type of observational unit forms a table** – store different entities (e.g., customers, orders, products) in separate tables to keep data organized and avoid mixing unrelated information.

---
hideInToc: true
---


### **Example of Untidy Data**

```python
df_untidy = pd.DataFrame({
    "Name": ["Alice", "Bob"],
    "Math_2023": [85, 90],
    "Science_2023": [88, 92]
})

print(df_untidy)
```

### Output:

```text
    Name  Math_2023  Science_2023
0  Alice         85            88
1    Bob         90            92
```

### Problems:

* Column names contain **multiple variables (Subject + Year)**
* Violates tidy principles


---
hideInToc: true
---


### **Tidy Version**

```python
df_tidy = pd.DataFrame({
    "Name": ["Alice", "Alice", "Bob", "Bob"],
    "Subject": ["Math", "Science", "Math", "Science"],
    "Year": [2023, 2023, 2023, 2023],
    "Marks": [85, 88, 90, 92]
})

print(df_tidy)
```

### Output:

```text
    Name  Subject  Year  Marks
0  Alice     Math  2023     85
1  Alice  Science  2023     88
2    Bob     Math  2023     90
3    Bob  Science  2023     92
```


---
hideInToc: true
---

## **When is Data Reshaping Required?**

### **1. Before Data Analysis**

Data often needs to be reshaped into a **tidy (long) format** to perform efficient analysis.

Functions like:
  * `groupby()`
  * Aggregations (`mean`, `sum`, `count`, etc.)
* Work best when variables are properly structured as columns.

```python
df_long.groupby("Subject")["Marks"].mean()
```

### **Output:**

```text
Subject
Math       87.5
Science    90.0
```

---
hideInToc: true
---

### **2. For Visualization**

Most modern visualization libraries (like seaborn) expect **long-format (tidy) data**.

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.barplot(data=df_long, x="Subject", y="Marks")
plt.show()
```

✔ **Benefits of reshaping for visualization:**

* Easier mapping of variables to axes
* Supports automatic grouping and coloring (`hue`)
* Reduces need for manual data manipulation

👉 Example:
You can easily extend plots:

```python
sns.barplot(data=df_long, x="Subject", y="Marks", hue="Student")
```


---
hideInToc: true
---

### **3. For Machine Learning**

Machine learning models typically require **structured numerical input**.

Reshaping is often needed for:

* **Feature engineering**

  * Creating new variables from existing ones
* **Encoding categorical variables**

  * Converting categories into numeric format
* **Matrix transformation**

  * Converting long data into wide format (e.g., one-hot encoding)


---
hideInToc: true
---

### **4. Handling Time-Series Data**

Time-series datasets are often stored in **wide format** (multiple columns for time periods), but analysis requires **long format**.

#### Example: Structured Time Data

```python
df_time = pd.DataFrame({
    "Month": ["Jan", "Feb", "Mar"],
    "Sales": [100, 150, 200]
})

print(df_time)
```

✔ This is already in tidy (long) format.

---
hideInToc: true
---
## **Key Takeaways**

* Data reshaping = **changing structure, not data**
* Two main formats:

  * **Wide → Human readable**
  * **Long → Analysis friendly**
* **Tidy data principles** ensure clean structure
* Essential for:

  * Analysis
  * Visualization
  * Machine Learning

---
hideInToc: true
transition: fade
---

# **Melting (Unpivoting)**

## **What is Melting?**

Melting is a data reshaping technique used to **convert data from wide format to long format**.

It transforms multiple columns into **key-value pairs**, making the dataset more suitable for analysis.

**Key Idea:**

* Columns → Rows
* Wide → Long
* Structured → Tidy format

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
transition: fade
---

## **Why Do We Use Melting?**

* **Simplifies Data Analysis**
  - Enables easy use of `groupby()` and aggregation functions.

* **Supports Visualization**
  - Libraries like seaborn and matplotlib work best with long (tidy) data.

* **Follows Tidy Data Principles**
  - Ensures each variable is a column and each observation is a row.

:: right ::

* **Useful for Time-Series Data**
  - Converts columns (e.g., months) into rows for better analysis and plotting.

* **Helpful for Survey Data**
  - Transforms multiple question columns into a clean question–response format.

* **Reduces Complexity**
  - Makes filtering, transformation, and processing more efficient.

---
hideInToc: true
transition: fade
---

## **Understanding the Concept**

### **Wide Format Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Alice", "Bob"],
    "Math": [85, 90],
    "Science": [88, 92]
})

print(df)
```

### **Output:**

```text
    Name  Math  Science
0  Alice    85       88
1    Bob    90       92
```

---
hideInToc: true
transition: fade
---

### **After Melting (Long Format)**

```python
df_melted = pd.melt(df, id_vars=["Name"], 
                    var_name="Subject", 
                    value_name="Marks")

print(df_melted)
```

### **Output:**

```text
    Name  Subject  Marks
0  Alice     Math     85
1    Bob     Math     90
2  Alice  Science     88
3    Bob  Science     92
```

---
hideInToc: true
transition: fade
---

## **Syntax of `pandas.melt()`**

```python
pd.melt(
    frame,
    id_vars=None,
    value_vars=None,
    var_name=None,
    value_name='value'
)
```

---
hideInToc: true
transition: fade
---

## **Parameters Explained**

<br/>

<div class="grid grid-cols-2 gap-10 p-1">
<div>

### **1. `id_vars` (Identifier Variables)**

* Columns that should **remain unchanged**
* They act as **unique identifiers**

```python
id_vars = ["Name"]
```

<br/>

### **2. `value_vars` (Measured Variables)**

* Columns that will be **unpivoted**
* If not specified → all non-id columns are used

```python
value_vars = ["Math", "Science"]
```

</div>
<div>

<br/>

### **3. `var_name`**

* Name for the new column that stores **old column names**

```python
var_name = "Subject"
```

<br/>

### **4. `value_name`**

* Name for the new column that stores **values**

```python
value_name = "Marks"
```

</div>
</div>

---
hideInToc: true
transition: fade
---

## **Full Example with All Parameters**

<div class="grid grid-cols-2 gap-5 py-4">
<div>

```python
df = pd.DataFrame({
    "Name": ["Alice", "Bob"],
    "Math": [85, 90],
    "Science": [88, 92],
    "English": [78, 85]
})

df_melted = pd.melt(
    df,
    id_vars=["Name"],
    value_vars=["Math", "Science", "English"],
    var_name="Subject",
    value_name="Marks"
)

print(df_melted)
```

</div>
<div>

### **Output:**

```text
    Name  Subject  Marks
0  Alice     Math     85
1    Bob     Math     90
2  Alice  Science     88
3    Bob  Science     92
4  Alice  English     78
5    Bob  English     85
```

</div>
</div>

---
layout: full
hideInToc: true
transition: fade
---

## **Identifier vs Value Variables**

When using melting, variables are divided into **identifier variables** and **value variables**.


<div class="grid grid-cols-2 gap-5 py-4">
<div>


### **Identifier Variables (`id_vars`)**

* Represent **entities, labels, or categories**
* Used to **identify each observation**
* These columns remain unchanged during melting

✔ **Examples:**

* Name
* Student ID
* Date
* Country

</div>
<div>

### **Value Variables (`value_vars`)**

* Represent **measurements or data values**
* These columns are **unpivoted into rows** during melting

✔ **Examples:**

* Marks
* Sales
* Revenue
* Temperature

</div>
</div>

---
hideInToc: true
transition: fade
---

## **Real-World Use Cases**

### **1. Survey Data**

#### Wide Format:

```python
df = pd.DataFrame({
    "Respondent": [1, 2],
    "Q1": ["Yes", "No"],
    "Q2": ["No", "Yes"]
})
```

#### Melted:

```python
pd.melt(df, id_vars=["Respondent"], 
        var_name="Question", value_name="Answer")
```

### Output:

```text
   Respondent Question Answer
0           1       Q1    Yes
1           2       Q1     No
2           1       Q2     No
3           2       Q2    Yes
```

---
hideInToc: true
transition: fade
---

### **2. Time-Series Data**

#### Wide Format:

```python
df = pd.DataFrame({
    "Product": ["A", "B"],
    "Jan": [100, 200],
    "Feb": [150, 250]
})
```

#### Melted:

```python
pd.melt(df, id_vars=["Product"], 
        var_name="Month", value_name="Sales")
```

### Output:

```text
  Product Month  Sales
0       A   Jan    100
1       B   Jan    200
2       A   Feb    150
3       B   Feb    250
```

---
hideInToc: true
transition: fade
---

## **Common Mistakes to Avoid**

* Forgetting `id_vars` → leads to incorrect reshaping
* Misnaming `var_name` and `value_name`
* Applying melt on already tidy data

## **When NOT to Use Melting**

* When data is already in **long/tidy format**
* When you need **aggregation → use pivot_table instead**
* When structure needs to go **long → wide (use pivot)**

---
hideInToc: true
transition: fade
---

## **Key Takeaways**

* Melting = **Wide → Long transformation**
* Core function: `pd.melt()`
* Important parameters:

  * `id_vars`
  * `value_vars`
  * `var_name`
  * `value_name`
* Essential for:

  * Tidy data
  * Visualization
  * Analysis workflows

---
hideInToc: true
transition: fade
---

# **Pivoting & Pivot Tables**

## **What is Pivoting?**

Pivoting is the process of **transforming data from long format back to wide format**.

It reorganizes data by:

* Turning **row values into columns**
* Structuring data for **better readability and summary**

**Key Idea:**

* Long → Wide
* Rows → Columns

---
hideInToc: true
transition: fade
---


## **Why Do We Use Pivoting?**

**To Create Summary Tables**
-  Quickly summarizes data by grouping values into a structured table format.

**To Prepare Data for Reporting**
-  Wide format is easier to read and commonly used in reports, dashboards, and spreadsheets.

**To Restructure Data After Melting**
-  Converts long (tidy) data back into a more compact wide format when needed.

**To Perform Aggregations and Analysis**
-  Helps compute statistics like `sum`, `mean`, or `count` across categories.

---
hideInToc: true
transition: fade
---

## **Understanding Pivoting**

### **Long Format Data**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Alice", "Alice", "Bob", "Bob"],
    "Subject": ["Math", "Science", "Math", "Science"],
    "Marks": [85, 88, 90, 92]
})

print(df)
```

### **Output:**

```text
    Name  Subject  Marks
0  Alice     Math     85
1  Alice  Science     88
2    Bob     Math     90
3    Bob  Science     92
```

---
hideInToc: true
transition: fade
---

## **Using `pivot()`**

### **Syntax**

```python
df.pivot(index, columns, values)
```

### **Example**

```python
pivot_df = df.pivot(index="Name", columns="Subject", values="Marks")
print(pivot_df)
```

### **Output:**

```text
Subject  Math  Science
Name                  
Alice      85       88
Bob        90       92
```


### **Key Parameters**

* **index** → Rows (unique identifiers)
* **columns** → Column headers
* **values** → Data to fill the table

---
hideInToc: true
transition: fade
---

## **Important Limitation of `pivot()`**

* It **does NOT handle duplicate entries**

### Example with duplicates:

```python
df_dup = pd.DataFrame({
    "Name": ["Alice", "Alice"],
    "Subject": ["Math", "Math"],
    "Marks": [85, 90]
})

df_dup.pivot(index="Name", columns="Subject", values="Marks")
```

### ❌ Error:

```text
ValueError: Index contains duplicate entries
```

---
hideInToc: true
transition: fade
---

## **Pivot Table (`pivot_table()`)**

To handle duplicate values, we use **pivot tables**, which allow **aggregation** (like mean, sum, count, etc.).

A pivot table groups data and summarizes it into a structured format, making large datasets easier to analyze and interpret.

<div class="grid grid-cols-2 gap-5">
<div>

## **Syntax**

```python
pd.pivot_table(
    data,
    index,
    columns,
    values,
    aggfunc='mean'
)
```

</div>
<div>

### **Parameters Explained**

* **data**
  The DataFrame you want to reshape.

* **index**
  Column(s) to group by → becomes **rows**.

* **columns**
  Column(s) to pivot → becomes **new columns**.

* **values**
  Column(s) to aggregate.

* **aggfunc**
  Function used for aggregation (default = `'mean'`).
  Examples: `'sum'`, `'count'`, `'min'`, `'max'`.


</div>
</div>

---
hideInToc: true
transition: fade
---

## **Why Use `pivot_table()` Instead of `pivot()`?**

* Handles **duplicate values**
* Performs **aggregation automatically**
* More flexible and powerful
* Similar to combining **groupby + reshape** in one step ([Rowan Nicholls][2])

---
hideInToc: true
transition: fade
---

## **Example with Aggregation**

```python
import pandas as pd
import numpy as np
df_dup = pd.DataFrame({
    "Name": ["Alice", "Alice", "Bob"],
    "Subject": ["Math", "Math", "Math"],
    "Marks": [85, 90, 95]
})

pivot_table_df = pd.pivot_table(
    df_dup,
    index="Name",
    columns="Subject",
    values="Marks",
    aggfunc="mean"
)

print(pivot_table_df)
```

### **Output:**

```text
Subject  Math
Name         
Alice    87.5
Bob      95.0
```

---
hideInToc: true
transition: fade
---

## **Aggregation Functions**

Pivot tables support multiple aggregation functions:

| Function | Description |
| -------- | ----------- |
| `mean`   | Average     |
| `sum`    | Total       |
| `count`  | Frequency   |
| `min`    | Minimum     |
| `max`    | Maximum     |


---
hideInToc: true
transition: fade
---

### **Example with Multiple Aggregations**

```python
pivot_multi = pd.pivot_table(
    df_dup,
    index="Name",
    columns="Subject",
    values="Marks",
    aggfunc=["mean", "sum"]
)

print(pivot_multi)
```

### **Output:**

```text
        mean   sum
Subject  Math  Math
Name               
Alice    87.5   175
Bob      95.0    95
```

---
hideInToc: true
transition: fade
---

## **Multi-Index Pivot Tables**

Pivot tables can create **hierarchical indexing (multi-level index)**.

<div class="grid grid-cols-2 gap-5">
<div>

### **Example**

```python
import pandas as pd
import numpy as np

df_multi = pd.DataFrame({
    "Name": ["Alice", "Alice", "Bob", "Bob"],
    "Subject": ["Math", "Science", "Math", "Science"],
    "Year": [2023, 2023, 2023, 2023],
    "Marks": [85, 88, 90, 92]
})

pivot_multi = pd.pivot_table(
    df_multi,
    index=["Name", "Year"],
    columns="Subject",
    values="Marks"
)

print(pivot_multi)
```

</div>
<div>

### **Output:**

```text
Subject       Math  Science
Name  Year                
Alice 2023     85       88
Bob   2023     90       92
```

</div>
</div>

---
hideInToc: true
transition: fade
---

## **Handling Missing Values in Pivot Tables**

If combinations are missing → NaN appears

```python
pivot_table_df = pd.pivot_table(
    df_multi,
    index="Name",
    columns="Subject",
    values="Marks",
    fill_value=0
)
```

---
hideInToc: true
transition: fade
---

## **Pivot vs Pivot Table (Key Differences)**

| Feature            | `pivot()`                    | `pivot_table()`                      |
| ------------------ | ---------------------------- | ------------------------------------ |
| Duplicate Handling | ❌ Not allowed (raises error) | ✅ Allowed (uses aggregation)         |
| Aggregation        | ❌ No                         | ✅ Yes (`mean`, `sum`, `count`, etc.) |
| Flexibility        | Low                          | High                                 |
| Use Case           | Clean, structured data       | Real-world messy data                |
| Error Handling     | Fails with duplicates        | Handles duplicates gracefully        |
| Default Behavior   | Simple reshape               | Aggregates using `mean` by default   |
| Multi-level Index  | ❌ Not supported well         | ✅ Supports hierarchical indexing     |

---
hideInToc: true
transition: fade
---

## **When to Use What?**

<div class="grid grid-cols-2 gap-5 p-5">
<div>

### **Use `pivot()` when:**

* Data has **no duplicates** (unique index–column pairs)
* You need **simple reshaping (long → wide)**
* No aggregation is required
* You want a **quick transformation without computation**

✔ **Best for:** Clean and well-structured datasets

</div>
<div>


### **Use `pivot_table()` when:**

* Data contains **duplicates**
* You need **aggregation** (`mean`, `sum`, `count`, etc.)
* You want **summary statistics**
* You need **flexibility** (handling missing values, multiple aggregations)

✔ **Best for:** Real-world datasets with repeated values

</div>
</div>


---
hideInToc: true
transition: fade
---

## **Real-World Example (Sales Analysis)**

```python
df_sales = pd.DataFrame({
    "Region": ["East", "East", "West", "West"],
    "Product": ["A", "B", "A", "B"],
    "Sales": [100, 150, 200, 250]
})

pivot_sales = pd.pivot_table(
    df_sales,
    index="Region",
    columns="Product",
    values="Sales",
    aggfunc="sum"
)

print(pivot_sales)
```

### **Output:**

```text
Product    A    B
Region           
East     100  150
West     200  250
```

---
hideInToc: true
transition: fade
---

## **Key Takeaways**

* Pivoting = **Long → Wide transformation**
* `pivot()`:

  * Simple reshaping
  * No duplicates allowed
* `pivot_table()`:

  * Handles duplicates
  * Supports aggregation
* Useful for:

  * Reporting
  * Summarization
  * Data analysis

---
hideInToc: true
transition: fade
---

# **Data Joining & Merging**

## **What is Data Joining & Merging?**

Data joining (or merging) is the process of **combining two or more datasets based on common columns (keys)**.

It is one of the most important operations in data preprocessing because real-world data is often split across multiple tables.

**Key Idea:**

* Combine datasets → Create a unified dataset for analysis

---
hideInToc: true
transition: fade
---

## **Why Do We Use Joining?**

* **Combine related datasets** – merge multiple datasets using common keys (e.g., ID, Name) to bring relevant information together

* **Enrich data** – add extra details (e.g., salary to employee data) to make the dataset more complete and useful

* **Support feature engineering** – combine data to create new features for better analysis or machine learning models

* **Work like SQL joins in Pandas** – use functions like `merge()` and `join()` similar to inner, left, right, and outer joins

---
hideInToc: true
transition: fade
---

## **`merge()` Function in pandas — Detailed Explanation**

The `merge()` function in **pandas** is used to **combine two DataFrames** based on common key columns (or index). It works very much like **SQL JOINs**, allowing you to join datasets in flexible ways.

### 🔎 **What It Does**

* It takes two DataFrames (`left` and `right`) and **joins them on one or more keys**.
* The result is a **new DataFrame** that contains columns from both inputs, aligned according to matching key values.
* If keys don’t match, depending on the join type, missing values are filled with `NaN`. ([Codecademy][2])

---

## **Basic Syntax**

```python
pd.merge(
    left,         # Left DataFrame
    right,        # Right DataFrame
    on=None,      # Common column name(s) to join on
    how='inner',  # Type of join
    left_on=None, # Join column(s) in left DataFrame
    right_on=None,# Join column(s) in right DataFrame
    left_index=False,
    right_index=False,
    suffixes=('_x', '_y')
)
```

---

## **Key Parameters Explained**

### **`left` and `right`**

* The two DataFrames to merge
* `left` determines the order in the result unless changed

### **`on`**

* Column name(s) used as **join keys** — must exist in both DataFrames
* If not specified, Pandas uses the **intersection of column names**

### **`left_on` and `right_on`**

* Specify join columns when **column names differ** between DataFrames
* Defines which column in `left` matches which in `right`

### **`left_index` and `right_index`**

* If **True**, the **index** is used as the join key instead of a column
* Useful when the DataFrame index represents the key

---

### **`how` — Merge Type (Join Type)**

| `how`     | Meaning                                                                  |
| --------- | ------------------------------------------------------------------------ |
| `'inner'` | Only rows with keys in both DataFrames. (default)                        |
| `'left'`  | All rows from left; missing from right → `NaN`.                          |
| `'right'` | All rows from right; missing from left → `NaN`.                          |
| `'outer'` | All rows from both DataFrames; matched where possible. ([Codecademy][2]) |

<br/>

### **`suffixes`**

* Adds suffixes to **overlapping column names** to avoid naming conflicts.
* Default suffixes are `('_x', '_y')`.


---
hideInToc: true
transition: fade
---

## **Understanding with Example**

<div class="grid grid-cols-2 gap-5 p-2">
<div>

### **Dataset 1: Student Info**

```python
import pandas as pd

df_students = pd.DataFrame({
    "ID": [1, 2, 3],
    "Name": ["Alice", "Bob", "Charlie"]
})

print(df_students)
```

</div>
<div>

### Output:

```text
   ID     Name
0   1    Alice
1   2      Bob
2   3  Charlie
```

</div>
</div>

<div class="grid grid-cols-2 gap-5 p-2">
<div>

### **Dataset 2: Marks**

```python
df_marks = pd.DataFrame({
    "ID": [1, 2, 4],
    "Marks": [85, 90, 75]
})

print(df_marks)
```

</div>
<div>

### Output:

```text
   ID  Marks
0   1     85
1   2     90
2   4     75
```

</div>
</div>

---
hideInToc: true
transition: fade
---

## **Types of Joins**

## **1. Inner Join**

#### **Definition**

Returns only the **matching rows** from both datasets.


### **Example**

```python
df_inner = pd.merge(df_students, df_marks, on="ID", how="inner")
print(df_inner)
```

### **Output:**

```text
   ID   Name  Marks
0   1  Alice     85
1   2    Bob     90
```

### **Key Points**

* Only common IDs (1, 2)
* Removes unmatched data

---
hideInToc: true
transition: fade
---

## **2. Left Join**

#### **Definition**

Returns **all rows from the left dataset** and matching rows from the right dataset.

### **Example**

```python
df_left = pd.merge(df_students, df_marks, on="ID", how="left")
print(df_left)
```

### **Output:**

```text
   ID     Name  Marks
0   1    Alice   85.0
1   2      Bob   90.0
2   3  Charlie    NaN
```

### **Key Points**

* Keeps all rows from `df_students`
* Missing values filled with **NaN**

---
hideInToc: true
transition: fade
---

## **3. Right Join**

#### **Definition**

Returns **all rows from the right dataset** and matching rows from the left dataset.

### **Example**

```python
df_right = pd.merge(df_students, df_marks, on="ID", how="right")
print(df_right)
```

### **Output:**

```text
   ID   Name  Marks
0   1  Alice     85
1   2    Bob     90
2   4    NaN     75
```

### **Key Points**

* Keeps all rows from `df_marks`
* Missing names become **NaN**

---
hideInToc: true
transition: fade
---

## **4. Outer Join (Full Join)**

### **Definition**

Returns **all rows from both datasets**, filling missing values with NaN.

### **Example**

```python
df_outer = pd.merge(df_students, df_marks, on="ID", how="outer")
print(df_outer)
```

### **Output:**

```text
   ID     Name  Marks
0   1    Alice   85.0
1   2      Bob   90.0
2   3  Charlie    NaN
3   4      NaN   75.0
```

### **Key Points**

* Combines everything
* Introduces **missing values**


---
hideInToc: true
transition: fade
---

## **Joining on Multiple Keys**

### **Example**

```python
df1 = pd.DataFrame({
    "ID": [1, 1, 2],
    "Subject": ["Math", "Science", "Math"],
    "Marks": [85, 88, 90]
})

df2 = pd.DataFrame({
    "ID": [1, 2],
    "Subject": ["Math", "Math"],
    "Grade": ["A", "A+"]
})

merged = pd.merge(df1, df2, on=["ID", "Subject"], how="inner")
print(merged)
```

### **Output:**

```text
   ID Subject  Marks Grade
0   1    Math     85     A
1   2    Math     90    A+
```

---
hideInToc: true
transition: fade
---

## **Index-Based Joining (`join()`)**

### **What is `join()`?**

* Used to join DataFrames based on **index**
* Simpler syntax compared to `merge()`

### **Example**

```python
df1 = pd.DataFrame({
    "Name": ["Alice", "Bob"]
}, index=[1, 2])

df2 = pd.DataFrame({
    "Marks": [85, 90]
}, index=[1, 2])

df_joined = df1.join(df2)
print(df_joined)
```

### **Output:**

```text
    Name  Marks
1  Alice     85
2    Bob     90
```

---
hideInToc: true
transition: fade
---

## **`merge()` vs `join()`**

| **Feature**                     | **`merge()`**                                                 | **`join()`**                                                    |
| ------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------- |
| **Key**                         | Works on **columns** by default                               | Works mostly on **index**                                       |
| **Flexibility**                 | **High** – can join on columns, indexes, or both              | **Moderate** – primarily index-based                            |
| **Use Case**                    | General-purpose joins on any keys                             | Simple index-based joining                                      |
| **Syntax Style**                | Functional (`pd.merge()`)                                     | Method (`df.join()`)                                            |
| **Default Join Type**           | **Inner** (only matching rows)                                | **Left** (keeps all rows of left DataFrame)  |
| **Multiple Keys**               | ✅ Supports multiple columns easily                            | ❌ Less intuitive for multi-key joins      |


---
hideInToc: true
transition: fade
---

## **Real-World Example**

### **Customer + Orders Data**

```python
customers = pd.DataFrame({
    "CustomerID": [1, 2],
    "Name": ["Alice", "Bob"]
})

orders = pd.DataFrame({
    "CustomerID": [1, 1, 2],
    "OrderAmount": [100, 150, 200]
})

merged = pd.merge(customers, orders, on="CustomerID", how="inner")
print(merged)
```

### **Output:**

```text
   CustomerID   Name  OrderAmount
0           1  Alice          100
1           1  Alice          150
2           2    Bob          200
```

---
hideInToc: true
transition: fade
---

## **Key Takeaways**

* Joining = **combining datasets using keys**
* Four main joins:

  * Inner
  * Left
  * Right
  * Outer
* `merge()` is the **most powerful and commonly used**
* Supports:

  * Multiple keys
  * Different column names
* `join()` is useful for **index-based operations**

---
hideInToc: true
transition: fade
---

# **Concatenation**

## **What is Concatenation?**

Concatenation is the process of **combining multiple DataFrames either row-wise or column-wise** without using any key.

Unlike merging:

* ❌ No join condition
* ✅ Just stacking data

**Key Idea:**

* Stack datasets → Increase rows or columns

---
hideInToc: true
transition: slide-up
---

## **Why Do We Use Concatenation?**

* **Combine datasets from different sources** – stack data from multiple files or tables into one unified dataset

* **Append new data batches** – easily add new rows from periodic data (e.g., monthly reports) to existing data

* **Merge similarly structured datasets** – combine datasets with the same columns without needing a key

* **Useful in ETL pipelines** – bring together cleaned data from different stages before loading into a system

* **Flexible (rows or columns)** – can stack data vertically (rows) or horizontally (columns) based on alignment

---
hideInToc: true
transition: fade
---

## **Types of Concatenation**

## **1. Row-wise Concatenation (Vertical Stacking)**

### **Definition**

* Adds rows from one DataFrame to another
* Columns must be **same or similar**

<div class="grid grid-cols-2 gap-5 p-2">
<div>

### **Example**

```python
import pandas as pd

df1 = pd.DataFrame({
    "Name": ["Alice", "Bob"],
    "Marks": [85, 90]
})

df2 = pd.DataFrame({
    "Name": ["Charlie", "David"],
    "Marks": [88, 92]
})

df_row = pd.concat([df1, df2])
print(df_row)
```
</div>
<div>

### **Output:**

```text
      Name  Marks
0    Alice     85
1      Bob     90
0  Charlie     88
1    David     92
```

</div>
</div>

---
hideInToc: true
transition: fade
---

### **Issue: Duplicate Index**

Notice index repetition (0,1 again)

### **Fix: Reset Index**

```python
df_row = pd.concat([df1, df2], ignore_index=True)
print(df_row)
```

### **Output:**

```text
      Name  Marks
0    Alice     85
1      Bob     90
2  Charlie     88
3    David     92
```

---
hideInToc: true
transition: fade
---

## **2. Column-wise Concatenation (Horizontal Stacking)**

<div class="grid grid-cols-2 gap-5 p-2">
<div>

### **Definition**

* Combines DataFrames **side-by-side**
* Based on index alignment

<br/>

### **Example**

```python
df1 = pd.DataFrame({
    "Name": ["Alice", "Bob"]
})

df2 = pd.DataFrame({
    "Marks": [85, 90]
})

df_col = pd.concat([df1, df2], axis=1)
print(df_col)
```
</div>
<div>

### **Output:**

```text
    Name  Marks
0  Alice     85
1    Bob     90
```

</div>
</div>


---
hideInToc: true
transition: fade
---


## **Syntax of `pd.concat()`**

```python
pd.concat(objs, axis=0, ignore_index=False)
```

<br/>

## **Parameters Explained**

### **1. `objs`**

* List of DataFrames to concatenate

```python
[df1, df2]
```

### **2. `axis`**

* `0` → Row-wise (default)
* `1` → Column-wise

### **3. `ignore_index`**

* Resets index when True

---
hideInToc: true
transition: fade
---

## **Handling Mismatched Columns**

### **Example**

```python
df1 = pd.DataFrame({
    "Name": ["Alice", "Bob"],
    "Math": [85, 90]
})

df2 = pd.DataFrame({
    "Name": ["Charlie", "David"],
    "Science": [88, 92]
})

df_concat = pd.concat([df1, df2], ignore_index=True)
print(df_concat)
```

### **Output:**

```text
      Name  Math  Science
0    Alice  85.0      NaN
1      Bob  90.0      NaN
2  Charlie   NaN     88.0
3    David   NaN     92.0
```

---
hideInToc: true
transition: fade
---

## **Controlling Join Behavior**

### **Default: Outer Join**

Includes all columns

### **Inner Join**

Keeps only common columns

```python
df_inner = pd.concat([df1, df2], join="inner", ignore_index=True)
print(df_inner)
```

### **Output:**

```text
      Name
0    Alice
1      Bob
2  Charlie
3    David
```


---
hideInToc: true
transition: fade
---

## **Adding Keys (Hierarchical Index)**

### **Example**

```python
df_concat = pd.concat([df1, df2], keys=["Class1", "Class2"])
print(df_concat)
```

### **Output:**

```text
             Name  Math  Science
Class1 0    Alice  85.0      NaN
       1      Bob  90.0      NaN
Class2 0  Charlie   NaN     88.0
       1    David   NaN     92.0
```

---
hideInToc: true
transition: fade
---

## **Concatenation vs Merge**

| **Feature**           | **Concatenation (`concat`)**                                   | **Merge (`merge`)**                                 |
| --------------------- | -------------------------------------------------------------- | --------------------------------------------------- |
| **Key required**      | ❌ No – doesn’t match on specific key columns                   | ✅ Yes – joins using common column(s) or index       |
| **Operation type**    | Stacking (vertical or horizontal)                              | Relational joining (like SQL JOIN)                  |
| **Flexibility**       | Moderate – simple appending                                    | High – supports different join types and conditions |
| **Use case**          | Combine similar structured data                                | Relational joins across complementary datasets      |

---
hideInToc: true
transition: fade
---

## **Real-World Example**

### **Monthly Sales Data**

```python
jan = pd.DataFrame({
    "Product": ["A", "B"],
    "Sales": [100, 150]
})

feb = pd.DataFrame({
    "Product": ["A", "B"],
    "Sales": [200, 250]
})

sales = pd.concat([jan, feb], ignore_index=True)
print(sales)
```

### **Output:**

```text
  Product  Sales
0       A    100
1       B    150
2       A    200
3       B    250
```

---
hideInToc: true
transition: fade
---

## **Key Takeaways**

* Concatenation = **stacking DataFrames**
* Two types:

  * Row-wise (`axis=0`)
  * Column-wise (`axis=1`)
* No key required
* Handles mismatched columns with NaN
* Useful for:

  * Data appending
  * Batch processing
