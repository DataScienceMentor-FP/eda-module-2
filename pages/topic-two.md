# **Understanding Missing Data**

## **What is Missing Data?**

Missing data refers to the **absence of values in a dataset where information should exist**.

In real-world datasets, missing values are extremely common and may appear as:

* `NaN` (Not a Number)
* `None`
* Blank cells
* Special placeholders (e.g., `"?"`, `"NA"`)

**Definition:**

* Missing data occurs when **no value is recorded for a variable in an observation**

---
hideInToc: true
transition: fade
---

## **Why Missing Data Occurs**

Missing values can arise due to:

* Human errors (skipped survey questions)
* System failures (sensor malfunction)
* Data corruption or loss
* Privacy concerns (users not sharing data)

---
hideInToc: true
transition: fade
---

## **Why Handling Missing Data is Important**

* Can **bias results**
* Reduces **data quality**
* Affects **model accuracy**
* Decreases **sample size**

👉 Understanding *why* data is missing is critical before deciding how to handle it

---
hideInToc: true
transition: fade
---

# **Types of Missing Data**

## **1. Missing Completely at Random (MCAR)**

### **Definition**

Data is MCAR when the **missingness is completely random and unrelated to any data (observed or unobserved)**.

👉 Probability of missing = same for all observations

### **Example**

* A sensor randomly fails while recording temperature
* A survey page crashes randomly

---
hideInToc: true
transition: fade
---

### **Code Example**

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Age": [25, 30, np.nan, 22, 28],
    "Salary": [50000, 60000, 55000, 52000, 58000]
})

print(df)
```

### **Output:**

```text
    Age  Salary
0  25.0   50000
1  30.0   60000
2   NaN   55000
3  22.0   52000
4  28.0   58000
```

👉 The missing value in `Age` is random → MCAR

---
hideInToc: true
---

## **2. Missing at Random (MAR)**

### **Definition**

Data is MAR when the **missingness depends on other observed variables but not on the missing value itself**.

👉 Missingness is systematic but explainable using other columns ([Scribbr][1])

### **Example**

* Younger people are less likely to report income
* Missing Salary depends on Age

---
hideInToc: true
---

### **Code Example**

```python
df = pd.DataFrame({
    "Age": [22, 25, 40, 35],
    "Salary": [np.nan, 50000, 70000, np.nan]
})

print(df)
```

### **Output:**

```text
   Age   Salary
0   22      NaN
1   25  50000.0
2   40  70000.0
3   35      NaN
```

👉 Missing Salary may depend on Age → MAR

---
hideInToc: true
---

## **3. Missing Not at Random (MNAR)**

### **Definition**

Data is MNAR when the **missingness is related to the missing value itself**.

👉 The reason for missing data is directly tied to the value ([Scribbr][1])

### **Example**

* People with low income do not report salary
* People with high weight avoid reporting weight

---
hideInToc: true
---

### **Code Example**

```python
df = pd.DataFrame({
    "Income": [20000, 50000, None, None],
    "Spending": [15000, 30000, 10000, 12000]
})

print(df)
```

### **Output:**

```text
    Income  Spending
0  20000.0     15000
1  50000.0     30000
2      NaN     10000
3      NaN     12000
```

👉 Missing Income may be low values → MNAR

---
layout: full
hideInToc: true
---

## **Identifying Missing Values in pandas**

<div class="grid grid-cols-2 gap-10 p-2">
<div>

### **1. `isnull()`**

```python
df.isnull()
```

### Output:

```text
   Income  Spending
0   False     False
1   False     False
2    True     False
3    True     False
```

### **2. Count Missing Values**

```python
df.isnull().sum()
```

</div>
<div>

### Output:

```text
Income      2
Spending    0
dtype: int64
```

### **3. `notnull()`**

```python
df.notnull()
```

</div>
</div>

---
layout: full
hideInToc: true
---

## **Key Differences Between MCAR, MAR, MNAR**

| Type | Depends On           | Bias   | Difficulty |
| ---- | -------------------- | ------ | ---------- |
| MCAR | Nothing              | No     | Easy       |
| MAR  | Observed data        | Medium | Moderate   |
| MNAR | Missing value itself | High   | Hard       |

---
layout: full
hideInToc: true
---

## **Key Takeaways**

* Missing data = **absence of values**
* Three main types:

  * **MCAR → completely random**
  * **MAR → depends on other variables**
  * **MNAR → depends on itself**
* Identifying type is crucial for:

  * Imputation
  * Model accuracy
  * Bias control

---
layout: full
hideInToc: true
---

# **Deletion Techniques**

## **What is Deletion in Data Cleaning?**

Deletion techniques involve **removing incomplete data (rows or columns) that contain missing values** using functions like `dropna()` in pandas.

* It is the **most straightforward approach**
* Commonly used during **initial data cleaning stages**
* Helps ensure **only valid data is used for analysis**

---
layout: full
hideInToc: true
---

## **Core Concept: `dropna()`**

In pandas, `dropna()` is used to **remove missing values** (such as `NaN`, `None`, or `pd.NaT`) from a DataFrame or Series.

It is commonly used in **data cleaning** to ensure that analysis or models work with complete and reliable data.


<div class="grid grid-cols-2 gap-5">
<div>

## **Parameters Explained**

**1. `axis` → Direction of Deletion**

- `axis=0` → Remove **rows** (default)
- `axis=1` → Remove **columns**

**2. `how` → Condition of Deletion**

- `"any"` → Drop if **any value is missing**
- `"all"` → Drop only if **all values are missing**


**3. `thresh` → Minimum Data Requirement**

</div>
<div>

- Keeps rows/columns with **minimum non-null values**
- Controls **data retention vs removal**

**4. `subset` → Target Specific Columns**

- Focus deletion on **important columns only**

**5. `inplace`**

- `True` → Modify original dataset
- `False` → Return new dataset

</div>
</div>

---
layout: full
hideInToc: true
---

## **1. Row Deletion**

**Row deletion** removes entire rows that contain missing values (`NaN`, `None`, etc.) from a DataFrame.

It is a common **data-cleaning technique** to keep only complete observations for accurate analysis or modeling.

### **Case 1: Drop Rows with ANY Missing Value**
<div class="grid grid-cols-2 gap-5 ">
<div>

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Name": ["Alice", "Bob", "Charlie"],
    "Marks": [85, np.nan, 90],
    "Age": [25, 30, np.nan]
})

print(df.dropna())
```

</div>
<div>

### **How It Works Under the Hood**

* `axis=0` (default): checks rows for missing values.
* `how='any'` (default): drops a row if **any** value in that row is missing.
* It returns a **new DataFrame** with those rows removed (unless `inplace=True` is set). 


</div>
</div>

---
hideInToc: true
---

### **Case 2: Drop Rows with *ALL* Missing Values**

In this case, you want to remove **only those rows where *every* value in the row is missing**.

When you pass `how="all"` to `dropna()`, pandas checks each row — and *only drops it if all of its values are `NaN` or missing*.


<div class="grid grid-cols-2 gap-5">
<div>

### **Example**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np
df = pd.DataFrame({
    "A": [np.nan, np.nan, 3],
    "B": [np.nan, np.nan, 4]
})

print(df.dropna(how="all"))
```

</div>
<div>

### **Explanation**

* Row **0** and **1** are dropped because **all values** in those rows are missing (`NaN`).
* Row **2** is kept because it has at least one **non‑missing value** (`3.0` and `4.0`).

</div>
</div>

---
hideInToc: true
---

### **Case 3: Selective Row Deletion (`subset`)**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Name": ["Alice", "Bob", "Charlie"],
    "Marks": [85, np.nan, 90],
    "Age": [25, 30, np.nan]
})

print(df.dropna(subset=["Marks"]))
```

### **Explanation**

* Only rows where **Marks is missing** are removed
* Age column is ignored

👉 `subset` allows focusing on **critical features only** ([Pandas DataFrame][2])

---
hideInToc: true
---

## **2. Column Deletion**

Column deletion with `dropna()` removes **features (variables/columns)** that contain missing values. This is useful when you want to keep only completely filled columns for analysis or modeling.

<div class="grid grid-cols-2 gap-5">
<div>

## **Example**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Math": [85, 90, np.nan],
    "Science": [88, np.nan, 92],
    "English": [70, 75, 80]
})

print(df.dropna(axis=1))
```

</div>
<div>

### **Explanation**

* **`axis=1`** tells pandas to drop **columns** instead of rows. 
* The **Math** column has a `NaN`, so it is removed. 
* The **Science** column also contains a missing value, so it is dropped. 
* Only the **English** column remains because it has **no missing values**.

</div>
</div>

---
hideInToc: true
---

## **3. Threshold-Based Deletion (Advanced Control)**

* Uses the **`thresh`** parameter to keep rows/columns with a **minimum number of non-missing values**

* More flexible than strict rules like “drop if any missing” or “drop if all missing”

* Provides **fine-grained control** over what data is kept or removed

### **How `thresh` Works**

* `thresh = n` → keep rows/columns with **at least `n` non-null values**

* Rows/columns with **fewer than `n` non-null values are dropped**

* Helps **retain partially filled but useful data** instead of removing it entirely

---
hideInToc: true
---

### **Example**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "A": [1, np.nan, 3],
    "B": [np.nan, 5, np.nan],
    "C": [7, 8, 9]
})

print(df.dropna(thresh=2))
```

### **Explanation**

* `thresh = 2` → keep rows with **at least 2 non-null values**

* In this example, **each row has ≥ 2 non-null values**, so **no rows are removed**

* Useful for **keeping partially complete data** instead of dropping it entirely

---
layout: full
hideInToc: true
---

## **4. Column Threshold Deletion (Advanced Control)**

* Keeps only columns with a **minimum number of non-missing values** using `thresh` with `axis=1`

* Avoids dropping columns for just a few missing values

### **Example**

```python
print(df.dropna(axis=1, thresh=2))
```

### **Explanation**

* **`axis=1`** → apply operation on **columns**

* **`thresh = 2`** → keep columns with **at least 2 non-null values**

* Columns with fewer valid values are **dropped**, helping remove **low-quality features**

---
hideInToc: true
---

## **5. Combined Usage (Real Control)**

You can combine **`subset`** and **`thresh`** in `dropna()` to control **which columns are checked** and **how many valid values are needed** to keep a row.

### **Example**

```python
df.dropna(subset=["Marks"], thresh=2)
```

### **Explanation**

* **`subset=["Marks"]`** → only the **“Marks” column** is checked for missing values; other columns are ignored

* **`thresh=2`** → requires **at least 2 non-null values** within the subset to keep the row

* Important note: if the subset has fewer columns than the `thresh` number, **no rows will meet the requirement**, so ensure your `thresh` value makes sense relative to the subset size

---
hideInToc: true
---

# **Practical Strategy (Very Important for Teaching)**

<div class="grid grid-cols-2 gap-2 my-2">
<div>

## **When to Drop Rows**

* ✔ Small dataset → avoid
* ✔ Large dataset → acceptable
* ✔ Missing data is MCAR → safe

## **When to Drop Columns**


* ✔ Column has **>50–70% missing values**
* ✔ Column is **not important**
* ✔ Feature adds **no predictive value**

</div>
<div>

## **When to Use Threshold**

* ✔ Moderate missing data
* ✔ Want to **retain partial information**
* ✔ Avoid aggressive deletion

</div>
</div>

---
layout: full
hideInToc: true
---

## **Strategy 1: Aggressive Cleaning**

```python
df.dropna()
```

➡ Only complete rows remain → Data loss high

## **Strategy 2: Smart Cleaning**

```python
df.dropna(subset=["Age"])
```

➡ Keeps important rows

## **Strategy 3: Threshold-Based**

```python
df.dropna(thresh=2)
```

➡ Keeps rows with sufficient data

---
layout: full
hideInToc: true
---

# **Advantages of Deletion**
* Very simple
* Fast execution
* No assumptions required
* Clean dataset instantly

# **Disadvantages (Critical Insight)**
* Loss of valuable information
* Reduces dataset size
* Can introduce **bias**
* Not suitable for:

  * Small datasets
  * MNAR data

---
layout: full
hideInToc: true
---

# **Key Takeaways**

* Core method: `dropna()`
* Control deletion using:

  * `axis`
  * `how`
  * `thresh`
  * `subset`
* Always think:

  * **What data am I losing?**
  * **Is deletion justified?**

---
hideInToc: true
---

# **Statistical Imputation**


## **What is Statistical Imputation?**

Statistical imputation is the process of **filling missing values using statistical measures** such as:

* Mean
* Median
* Mode

Instead of deleting data, we **replace missing values with estimated values**, preserving dataset size.

**Definition:**

* Statistical imputation replaces missing values using **central tendency measures of the data**

---
hideInToc: true
---

## **Why Use Statistical Imputation?**

* Prevent **data loss**
* Maintain **dataset size**
* Improve **model performance**
* Required because many ML models **cannot handle NaN values** ([pythontutorials][2])

---
hideInToc: true
---

# **Types of Statistical Imputation**

### **1. Mean Imputation**

Mean imputation replaces missing values with the **average of the column**.

$$\text{Mean} = \frac{\sum x_i}{n}$$

## **When to Use**

* Numerical data
* Data is **normally distributed**
* No extreme outliers

👉 Mean reflects overall dataset level but is sensitive to outliers ([quantumailabs.net][3])

---
hideInToc: true
---

## **Example**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Marks": [80, 85, np.nan, 90, 95]
})

df["Marks_filled"] = df["Marks"].fillna(df["Marks"].mean())

print(df)
```


## **Explanation**

* Mean = (80+85+90+95)/4 = **87.5**
* Missing value replaced with **87.5**


---
hideInToc: true
---

## **2. Median Imputation**

Median imputation replaces missing values with the **middle value of sorted data**.

$$\text{Median} = x_{(\frac{n+1}{2})} \text{ (odd)}, \quad
\frac{x_{(n/2)} + x_{(n/2+1)}}{2} \text{ (even)}$$

## **When to Use**

* Numerical data
* Data is **skewed**
* Presence of **outliers**

👉 Median is robust and not affected by extreme values

---
hideInToc: true
---

## **Example**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np
df = pd.DataFrame({
    "Income": [20000, 30000, 100000, np.nan, 40000]
})

df["Income_filled"] = df["Income"].fillna(df["Income"].median())

print(df)
```

## **Explanation**

* Sorted values → 20000, 30000, 40000, 100000
* Median = **30000**

---
hideInToc: true
---

## **3. Mode Imputation**

Mode imputation replaces missing values with the **most frequently occurring value**.

$$\text{Mode} = \text{value that occurs most frequently in the dataset}$$


### **When to Use**

* Categorical data
* Discrete numerical values

👉 Mode is best for categorical variables where averaging is not meaningful ([pythonthontutorials][2])

---
hideInToc: true
---

## **Example**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np
df = pd.DataFrame({
    "City": ["Chennai", "Salem", "Chennai", np.nan, "Chennai"]
})

df["City_filled"] = df["City"].fillna(df["City"].mode()[0])

print(df)
```

## **Explanation**

* Mode = **Chennai** (most frequent)
* Missing replaced with "Chennai"

---
hideInToc: true
---

# **Comparison: Mean vs Median vs Mode**

| Method | Data Type   | Best For            | Sensitive to Outliers |
| ------ | ----------- | ------------------- | --------------------- |
| Mean   | Numerical   | Normal distribution | ✅ Yes                 |
| Median | Numerical   | Skewed data         | ❌ No                  |
| Mode   | Categorical | Frequent categories | ❌ No                  |

---
hideInToc: true
---

# **Combined Example (All Methods)**

```python {monaco-run} {autorun:false}
import pandas as pd
import numpy as np
df = pd.DataFrame({
    "Age": [25, 30, np.nan, 28],
    "Salary": [50000, 60000, 70000, np.nan],
    "City": ["Chennai", "Salem", np.nan, "Chennai"]
})

df["Age"] = df["Age"].fillna(df["Age"].mean())
df["Salary"] = df["Salary"].fillna(df["Salary"].median())
df["City"] = df["City"].fillna(df["City"].mode()[0])

print(df)
```

---
hideInToc: true
---

# **When to Use Each Method (Decision Logic)**

## **Use Mean When**

* Data is **symmetric**
* No extreme values

## **Use Median When**

* Data is **skewed**
* Outliers exist

## **Use Mode When**

* Data is **categorical**
* Most frequent value is meaningful

---
hideInToc: true
---

# **Limitations of Statistical Imputation**

* Ignores relationships between variables
* Reduces data variability
* Can introduce **bias**
* Not suitable for complex datasets

👉 These methods assume data is **MCAR or MAR**, otherwise results may be misleading ([Shiksha][5])

---
hideInToc: true
---

# **Key Takeaways**

* Statistical imputation = **filling missing values using statistics**
* Three main methods:

  * Mean → average
  * Median → middle value
  * Mode → most frequent value
* Choice depends on:

  * Data type
  * Distribution
  * Presence of outliers

---
hideInToc: true
---

# **Advanced Imputation**

## **What is Advanced Imputation?**

Advanced imputation techniques go beyond simple statistical methods (mean/median/mode) and use:

* Data patterns
* Neighbor relationships
* Time-based continuity
* Machine learning models

**Definition:**

* Advanced imputation uses **data relationships and structure to estimate missing values more accurately** 

---
hideInToc: true
---

## **Why Do We Need Advanced Imputation?**

* Simple methods ignore **relationships between variables**
* Real-world data is often:

  * Complex
  * Non-linear
  * Time-dependent

👉 Advanced methods provide **better accuracy and realistic values**

---
hideInToc: true
---

# **1. KNN Imputation (K-Nearest Neighbors)**

KNN imputation fills missing values using **similar data points (neighbors)**.

👉 It finds the **K closest rows** and uses their values to estimate the missing value ([aicodesnippet.com][2])

## **How It Works**

1. Find similar rows based on other features
2. Select K nearest neighbors
3. Compute average (or weighted value)
4. Fill missing value

---
hideInToc: true
---

## **Example**

```python
from sklearn.impute import KNNImputer
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Age": [25, 30, np.nan, 35],
    "Salary": [50000, 60000, 55000, np.nan]
})

imputer = KNNImputer(n_neighbors=2)
df_imputed = pd.DataFrame(imputer.fit_transform(df), columns=df.columns)

print(df_imputed)
```

### **Output**

```text
    Age   Salary
0  25.0  50000.0
1  30.0  60000.0
2  27.5  55000.0
3  35.0  57500.0
```

---
hideInToc: true
---

## **Advantages**

* Uses **data similarity**
* More accurate than mean/median
* Works well for **numerical datasets**

## **Disadvantages**

* Computationally expensive
* Requires tuning (`n_neighbors`)
* Not ideal for large datasets

---
hideInToc: true
---

# **2. Interpolation Techniques**

Interpolation fills missing values based on **trend between surrounding values**.

👉 It estimates values using **mathematical relationships** ([geeksforgeeks.org][3])

## **Types of Interpolation**

* Linear
* Polynomial
* Spline

👉 Advanced interpolation methods can model **non-linear patterns** ([KDnuggets][4])

---
hideInToc: true
---

## **Example (Linear Interpolation)**

```python
df = pd.DataFrame({
    "Marks": [80, np.nan, np.nan, 90]
})

df["Interpolated"] = df["Marks"].interpolate(method="linear")

print(df)
```

### **Output**

```text
   Marks  Interpolated
0   80.0          80.0
1    NaN          83.3
2    NaN          86.6
3   90.0          90.0
```

---
hideInToc: true
---

## **Advantages**

* Captures **trend in data**
* Ideal for **time-series**
* Maintains continuity

## **Disadvantages**

* Assumes pattern exists
* Can be inaccurate for random data

---
hideInToc: true
---

# **3. Forward Fill & Backward Fill**

These methods fill missing values using **adjacent values**.

* Forward Fill (`ffill`) → previous value
* Backward Fill (`bfill`) → next value

👉 These methods propagate nearest valid observations 

<div class="grid grid-cols-2 gap-5">
<div>


## **Example**

```python
df = pd.DataFrame({
    "Sales": [100, np.nan, np.nan, 200]
})

df["Forward"] = df["Sales"].fillna(method="ffill")
df["Backward"] = df["Sales"].fillna(method="bfill")

print(df)
```

</div>
<div>

### **Output**

```text
   Sales  Forward  Backward
0  100.0    100.0     100.0
1    NaN    100.0     200.0
2    NaN    100.0     200.0
3  200.0    200.0     200.0
```

</div>
</div>

---
hideInToc: true
---

# **4. Model-Based Imputation (Overview)**


Uses machine learning models to **predict missing values**.

👉 Missing value treated as a **target variable**

<div class="grid grid-cols-2 gap-5">
<div>

## **Approaches**

* Linear Regression
* Decision Trees
* Random Forest


## **Example (Conceptual)**

```python
from sklearn.linear_model import LinearRegression

# Train model on known data
# Predict missing values
```

</div>
<div>

## **How It Works**

1. Split dataset into:

   * Known values
   * Missing values
2. Train model on known data
3. Predict missing values

</div>
</div>

---
hideInToc: true
---

# **Comparison of Advanced Techniques**

| Method           | Best For         | Complexity | Accuracy  |
| ---------------- | ---------------- | ---------- | --------- |
| KNN              | Numerical data   | Medium     | High      |
| Interpolation    | Time-series      | Medium     | High      |
| Forward/Backward | Sequential data  | Low        | Medium    |
| Model-based      | Complex datasets | High       | Very High |

---
hideInToc: true
---

# **When to Use What? (Decision Strategy)**

<div class="grid grid-cols-2 gap-5">
<div>

## **Use KNN When**

* Data has **relationships between features**
* Dataset is not too large

## **Use Interpolation When**

* Data is **time-based**
* Values follow a trend

</div>
<div>

## **Use Forward/Backward Fill When**

* Data is **sequential**
* Small gaps exist

## **Use Model-Based When**

* High accuracy required
* Dataset is complex

</div>
</div>

---
hideInToc: true
---

# **Real-World Example**

```python
df = pd.DataFrame({
    "Temperature": [30, np.nan, np.nan, 35],
    "Humidity": [60, 65, np.nan, 70]
})

# Interpolation
df["Temperature"] = df["Temperature"].interpolate()

# Forward fill
df["Humidity"] = df["Humidity"].fillna(method="ffill")

print(df)
```

### **Output**

```text
   Temperature  Humidity
0         30.0      60.0
1         31.6      65.0
2         33.3      65.0
3         35.0      70.0
```

---
hideInToc: true
---

# **Key Takeaways**

* Advanced imputation uses:

  * Relationships
  * Trends
  * Machine learning
* Techniques include:

  * KNN
  * Interpolation
  * Forward/Backward fill
  * Model-based methods
* More accurate but:

  * More complex
  * Requires careful selection
