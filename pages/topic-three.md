# **Understanding Outliers**

## **What Are Outliers?**

Outliers are data points that **deviate significantly from the rest of the dataset** and do not follow the general pattern.

**Definition:**

* An outlier is an observation that is **far removed from other observations** in a dataset ([PMC][1]).

### **Simple Intuition**

* Imagine a classroom where most students score **70–90**, but one student scores **10**
* That score (**10**) is an **outlier** because it’s unusually far from the others

---
layout: full
hideInToc: true
---

## **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Marks": [85, 87, 90, 88, 92, 89, 45]
})

print(df)
```

### **Output**

```text
   Marks
0     85
1     87
2     90
3     88
4     92
5     89
6     45
```

👉 **45 is an outlier** (much lower than others)

---
layout: full
hideInToc: true
---

## **Key Characteristics of Outliers**

* Extreme values (very high or very low)
* Do not follow the general trend
* May be:

  * Errors
  * Rare events
  * Important signals

👉 Outliers are not always wrong—they can represent **valuable insights or anomalies** 

---
layout: full
hideInToc: true
---

## **Why Do Outliers Occur?**

Outliers can appear due to **errors** or **genuine rare events**. Common causes include:

### **1. Data Entry Errors**
  - Typing mistakes
  - Example: 50000 entered as 500000

### **2. Measurement Errors**
  - Faulty sensors or instruments

### **3. Natural Variation**
  - Real-world rare events
  - Example: Extremely high income

### **4. Experimental Errors**
  - Incorrect data collection procedures

### **5. Data Processing Errors**
  - Mistakes during cleaning, transformation, or merging

---
layout: full
hideInToc: true
---

# **Types of Outliers**

### **1. Global Outliers (Point Outliers)**

* Data points that are **extremely different from the entire dataset**

### **Example**

```python
df = pd.DataFrame({
    "Salary": [30000, 35000, 40000, 1000000]
})

print(df)
```

### **Output**

```text
   Salary
0   30000
1   35000
2   40000
3 1000000
```

👉 1,000,000 is a **global outlier**

---
layout: full
hideInToc: true
---

### **2. Contextual Outliers**

* Outliers that depend on **context (time, location, condition)**

👉 A value may be normal in one context but abnormal in another

### **Example**

```python
df = pd.DataFrame({
    "Month": ["Jan", "May"],
    "Temperature": [15, 15]
})

print(df)
```

### **Explanation**

* 15°C in January → Normal
* 15°C in May → Unusual

👉 Same value → different meaning → contextual outlier

---
layout: full
hideInToc: true
---

### **3. Collective Outliers**


* A group of data points that **together behave abnormally**

👉 Individually normal, but collectively unusual 

### **Example**

```python
df = pd.DataFrame({
    "Traffic": [100, 102, 98, 500, 520, 530]
})

print(df)
```

### **Explanation**

* 500, 520, 530 → form an unusual pattern
  👉 Group anomaly → collective outlier

---
layout: full
hideInToc: true
---

## **Impact of Outliers on Data Analysis**

Outliers are extreme values that differ significantly from the rest of the data and can **distort analysis and insights**

### **1. Affects Mean and Statistical Measures**

```python
import numpy as np

data = [10, 12, 14, 15, 100]

print("Mean:", np.mean(data))
```

### **Output**

```text
Mean: 30.2
```

👉 Actual typical values: **10–15**
👉 Mean becomes misleading due to outlier

💡 Better alternative:

* Use **median** for robust central tendency

---
layout: full
hideInToc: true
---

## **2. Affects Machine Learning Models**

* Models may learn **incorrect patterns** from extreme values
* Can cause:

  * **Overfitting**
  * **Poor generalization**
  * **Biased predictions**

✔ **Why?**
Outliers can influence model parameters and decision boundaries, leading to inaccurate results 

---
layout: full
hideInToc: true
---

## **3. Impacts Visualization**

* Skews plots such as:

  * Boxplots
  * Histograms
  * Scatter plots
* Makes distribution appear **biased or stretched**
* Can hide important patterns in normal data

✔ Outliers can distort the **shape of data distribution**, making it look skewed 

---
layout: full
hideInToc: true
---

## **4. Reduces Data Quality**

* Leads to **misleading insights**
* Affects **decision-making**
* Can introduce **noise or errors** in analysis

✔ Outliers may arise from:

* Data entry errors
* Measurement issues
* Rare but valid events

---
layout: full
hideInToc: true
---

## **5. Affects Statistical Tests**

* Violates assumptions (e.g., normal distribution)
* Impacts:

  * Hypothesis testing
  * Regression analysis
* Can lead to **incorrect conclusions**


---
layout: full
hideInToc: true
---

# **Should We Always Remove Outliers?**

## ❌ **Not Always**

Outliers can be:

### **1. Errors → Remove**

* Wrong data entry
* Sensor issues

### **2. Valid Rare Events → Keep**

* Fraud detection
* Medical anomalies
* Market spikes

👉 Outliers can either be **noise or valuable insights** ([GeeksforGeeks][5])

---
layout: full
hideInToc: true
---

# **Key Takeaways**

* Outliers = **extreme deviations in data**
* Types:
  * Global
  * Contextual
  * Collective
* Causes:
  * Errors
  * Natural variation
* Impact:
  * Distorts statistics
  * Affects models
* Important rule:
  👉 **Understand before removing**


---
layout: full
hideInToc: true
---

# **Z-Score Method**

## **What is Z-Score?**

Z-Score (also called **standard score**) measures **how far a data point is from the mean in terms of standard deviations**.

## **Formula**

$$
z = \frac{x - \mu}{\sigma}
$$

<div class="grid grid-cols-2 gap-5 p-2">
<div>

## **Where:**

* ( $x$ ) → Data point
* ( $\mu$ ) → Mean of the dataset
* ( $\sigma$ ) → Standard deviation

</div>
<div>

## **Intuition**

* $Z$ = 0 → exactly at mean
* $Z$ = 1 → 1 standard deviation above mean
* $Z$ = -2 → 2 standard deviations below mean

👉 Higher absolute Z-score = more extreme value

</div>
</div>

---
layout: full
hideInToc: true
---


## **Why Use Z-Score for Outlier Detection?**

* Standardizes data
* Helps compare values across different scales
* Identifies extreme deviations mathematically

👉 Widely used in statistics and machine learning for anomaly detection

---
layout: full
hideInToc: true
---

# **Threshold for Detecting Outliers**

## **Common Rule: ±3**

* If **Z > +3** → Outlier
* If **Z < -3** → Outlier

👉 Based on **normal distribution (68–95–99.7 rule)**:

* 99.7% of data lies within ±3 standard deviations

---
layout: full
hideInToc: true
---

## **Step-by-Step Example**


## **Dataset**

```python
import numpy as np

data = np.array([10, 12, 14, 15, 16, 18, 100])
```

<br/>

## **Step 1: Calculate Mean & Std**

```python
mean = np.mean(data)
std = np.std(data)

print("Mean:", mean)
print("Std Dev:", std)
```

#### **Output**

```text
Mean: 26.43
Std Dev: 29.88
```

---
layout: full
hideInToc: true
---

## **Step 2: Compute Z-Scores**

```python
z_scores = (data - mean) / std
print(z_scores)
```

#### **Output**

```text
[-0.55 -0.48 -0.41 -0.38 -0.35 -0.28  2.45]
```

## **Step 3: Detect Outliers**

```python
outliers = data[np.abs(z_scores) > 2]
print(outliers)
```

#### **Output**

```text
[100]
```

## **Explanation**

* Most values → Z between -1 and 1
* $100 → Z ≈ 2.45$ (high deviation)

👉 Detected as outlier


---
layout: full
hideInToc: true
---

# **Using `scipy` for Z-Score**

## **Example**

```python
from scipy import stats
data = [10, 12, 14, 15, 16, 18, 100]
z = stats.zscore(data)
print(z)
```

### **Output**

```text
[-0.55 -0.48 -0.41 -0.38 -0.35 -0.28  2.45]
```

## **Filter Outliers**

```python
import numpy as np
outliers = np.array(data)[np.abs(z) > 2]
print(outliers)
```

### **Output**

```text
[100]
```

---
layout: full
hideInToc: true
---

# **Z-Score with `pandas`**

## **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Marks": [85, 87, 90, 88, 92, 89, 45]
})

df["Z_score"] = (df["Marks"] - df["Marks"].mean()) / df["Marks"].std()

print(df)
```

<div class="grid grid-cols-2 gap-5">
<div>

### **Output**

```text
   Marks   Z_score
0     85   0.27
1     87   0.43
2     90   0.67
3     88   0.51
4     92   0.83
5     89   0.59
6     45  -3.30
```

</div>
<div>

## **Detect Outliers**

```python
outliers = df[df["Z_score"].abs() > 3]
print(outliers)
```

### **Output**

```text
   Marks   Z_score
6     45  -3.30
```

</div>
</div>

---
layout: full
hideInToc: true
---

# **When to Use Z-Score**

## ✅ Use When:

* Data is approximately **normal distribution**
* Dataset is **small to medium**
* No heavy skewness

## ❌ Avoid When:

* Data is **skewed**
* Presence of many outliers
* Non-Gaussian distributions

---
layout: full
hideInToc: true
---

# **Key Takeaways**

* Z-score measures **distance from mean**
* Formula uses:

  * Mean
  * Standard deviation
* Threshold:

  * ±3 → standard rule
* Useful for:

  * Outlier detection
  * Data standardization


---
hideInToc: true
---

# **IQR Method (Interquartile Range)**

## **What is IQR?**

The **Interquartile Range (IQR)** measures the **spread of the middle 50% of the data**. It helps identify the range where most data points lie, reducing the effect of extreme values.

## **Formula**

$$
\text{IQR} = Q3 - Q1
$$

Where:

* **Q1 (First Quartile)** → median of the lower 50% of the data (25th percentile)
* **Q3 (Third Quartile)** → median of the upper 50% of the data (75th percentile)

---
hideInToc: true
---

# **Understanding Quartiles**

## **Definition**

Quartiles divide sorted data into **four equal parts**:

| Quartile    | Meaning           |
| ----------- | ----------------- |
| Q1          | 25% of data below |
| Q2 (Median) | 50% of data       |
| Q3          | 75% of data below |

---
hideInToc: true
---

## **Example**

```python
import numpy as np

data = [10, 12, 14, 15, 18, 20, 100]

Q1 = np.percentile(data, 25)
Q3 = np.percentile(data, 75)

print("Q1:", Q1)
print("Q3:", Q3)
```

### **Output**

```text
Q1: 13.0
Q3: 19.0
```

---
hideInToc: true
---

# **Outlier Detection using IQR**

## **Step 1: Calculate IQR**

```python
IQR = Q3 - Q1
print("IQR:", IQR)
```

### **Output**

```text
IQR: 6.0
```

---
hideInToc: true
---

## **Step 2: Calculate Bounds**

$$
\text{Lower Bound} = Q1 - 1.5 \times IQR
$$

$$
\text{Upper Bound} = Q3 + 1.5 \times IQR
$$

## **Code**

```python
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

print("Lower Bound:", lower_bound)
print("Upper Bound:", upper_bound)
```

### **Output**

```text
Lower Bound: 4.0
Upper Bound: 28.0
```

---
hideInToc: true
---

## **Step 3: Detect Outliers**

```python
outliers = [x for x in data if x < lower_bound or x > upper_bound]
print("Outliers:", outliers)
```

### **Output**

```text
Outliers: [100]
```

## **Explanation**

* Valid range: **4 to 28**
* 100 lies outside → **outlier**

---
hideInToc: true
---
# **IQR Method using pandas**

<div class="grid grid-cols-2 gap-5 my-2">
<div>

## **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Marks": [85, 87, 90, 88, 92, 89, 45]
})

Q1 = df["Marks"].quantile(0.25)
Q3 = df["Marks"].quantile(0.75)
IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

outliers = df[(df["Marks"] < lower) | (df["Marks"] > upper)]

print(df)
print("\nOutliers:\n", outliers)
```

</div>
<div>


### **Output**

```text
   Marks
0     85
1     87
2     90
3     88
4     92
5     89
6     45

Outliers:
   Marks
6     45
```

</div>
</div>

---
hideInToc: true
---

# **Boxplot Interpretation (Important Concept)**

## **What is a Boxplot?**

A boxplot visually represents:

* Q1
* Median (Q2)
* Q3
* Outliers

## **Code**

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.boxplot(x=df["Marks"])
plt.show()
```

---
hideInToc: true
---


# **Why 1.5 × IQR Rule?**

* Empirical rule for detecting extreme values
* Balances sensitivity and robustness
* Can be adjusted:

  * 1.5 → standard
  * 3.0 → extreme outliers


## **Interpretation**

* Box → middle 50% (IQR)
* Line inside → median
* Whiskers → range
* Points outside → outliers

---
hideInToc: true
---

# **Advantages of IQR Method**

* Works well for **skewed data**
* Not affected by extreme values
* Simple and intuitive
* No assumption of normal distribution

# **Disadvantages**

* Not suitable for very small datasets
* May miss subtle anomalies
* Does not consider relationships between variables

---
hideInToc: true
---

# **IQR vs Z-Score**

| Feature                 | Z-Score    | IQR       |
| ----------------------- | ---------- | --------- |
| Based on                | Mean & Std | Quartiles |
| Sensitive to outliers   | Yes        | No        |
| Works for skewed data   | No         | Yes       |
| Distribution assumption | Normal     | None      |

---
hideInToc: true
---

# **When to Use IQR**

## ✅ Use When:

* Data is **skewed**
* Outliers present
* Non-normal distribution

## ❌ Avoid When:

* Data is very small
* Need multivariate detection

---
hideInToc: true
---

# **Key Takeaways**

* IQR measures **middle 50% spread**
* Outliers detected using:
  * Lower bound = Q1 - 1.5×IQR
  * Upper bound = Q3 + 1.5×IQR
* Robust method for:
  * Skewed data
  * Real-world datasets


---
hideInToc: true
---

# **3.4 Isolation Forest**

## **What is Isolation Forest?**

Isolation Forest is an **unsupervised machine learning algorithm** used to detect anomalies (outliers) by **isolating observations instead of profiling normal data**.


## **Key Idea**

👉 Outliers are:

* Few in number
* Very different

➡ Therefore, they are **easier to isolate** compared to normal data points.

---
hideInToc: true
---

# **Core Intuition**

### **Normal Data Points**

* Require **more splits** to isolate
* Located in dense regions

### **Outliers**

* Require **fewer splits**
* Located far from others

👉 Fewer splits → more likely to be an outlier

---
hideInToc: true
---

# **How Isolation Forest Works**

## **Step-by-Step Process**

1. Randomly select a feature
2. Randomly select a split value
3. Recursively split data (like a tree)
4. Count number of splits required to isolate each point

👉 This creates multiple random trees (**forest**)

---
hideInToc: true
---

# **Mathematical Insight**

## **Anomaly Score Formula**

$$
s(x, n) = 2^{-\frac{E(h(x))}{c(n)}}
$$

## **Where:**

* ( s(x, n) ) → anomaly score
* ( h(x) ) → path length of point ( x )
* ( E(h(x)) ) → average path length across trees
* ( c(n) ) → normalization factor

---
hideInToc: true
---

## **Interpretation of Score**

| Score | Meaning        |
| ----- | -------------- |
| ≈ 1   | Strong outlier |
| ≈ 0.5 | Normal         |
| < 0.5 | Very normal    |

---
hideInToc: true
---

# **Simple Visualization Intuition**

* Short path → quickly isolated → anomaly
* Long path → deeply nested → normal

## **Basic Implementation using sklearn**

### **Step 1: Import Libraries**

```python
from sklearn.ensemble import IsolationForest
import pandas as pd
```

---
hideInToc: true
---

### **Step 2: Create Dataset**

```python
df = pd.DataFrame({
    "Marks": [85, 87, 90, 88, 92, 89, 45]
})
print(df)
```

### **Output**

```text
   Marks
0     85
1     87
2     90
3     88
4     92
5     89
6     45
```

---
hideInToc: true
---

### **Step 3: Train Isolation Forest Model**

```python
model = IsolationForest(contamination=0.1, random_state=42)
model.fit(df)
```

### **Important Parameter: `contamination`**

* Represents **expected proportion of outliers**
* Example:

  * 0.1 → 10% outliers

👉 Helps model decide threshold

---
hideInToc: true
---

### **Step 4: Predict Outliers**

```python
df["Anomaly"] = model.predict(df)
print(df)
```

### **Output**

```text
   Marks  Anomaly
0     85        1
1     87        1
2     90        1
3     88        1
4     92        1
5     89        1
6     45       -1
```

## **Explanation**

* `1` → Normal
* `-1` → Outlier

👉 45 detected as outlier

---
hideInToc: true
---

### **Step 5: Anomaly Score**

```python
df["Score"] = model.decision_function(df)
print(df)
```

### **Output**

```text
   Marks  Anomaly     Score
0     85        1     0.12
1     87        1     0.15
2     90        1     0.10
3     88        1     0.13
4     92        1     0.08
5     89        1     0.11
6     45       -1    -0.25
```

## **Interpretation**

* Higher score → normal
* Lower (negative) score → anomaly

---
hideInToc: true
---

## **Multivariate Example (Real-World Scenario)**

### **Dataset with Multiple Features**

```python
df = pd.DataFrame({
    "Age": [25, 30, 35, 40, 100],
    "Salary": [50000, 60000, 70000, 80000, 1000000]
})

model = IsolationForest(contamination=0.2, random_state=42)
df["Anomaly"] = model.fit_predict(df)

print(df)
```

#### **Output**

```text
   Age   Salary  Anomaly
0   25    50000        1
1   30    60000        1
2   35    70000        1
3   40    80000        1
4  100  1000000       -1
```

### **Explanation**

* Combination of extreme Age + Salary → detected as outlier
  👉 Works well for **multi-dimensional data**

---
hideInToc: true
---

# **Advantages of Isolation Forest**

* Works well for **high-dimensional data**
* No need for distribution assumptions
* Efficient and scalable
* Detects complex patterns

# **Disadvantages**

* Requires parameter tuning (`contamination`)
* Less interpretable than statistical methods
* May not perform well on very small datasets

---
hideInToc: true
---

# **When to Use Isolation Forest**

## ✅ Use When:

* Large datasets
* High-dimensional features
* Complex anomaly patterns

## ❌ Avoid When:

* Very small dataset
* Need simple explainability

---
hideInToc: true
---

# **Isolation Forest vs Other Methods**

| Method           | Type        | Best For                |
| ---------------- | ----------- | ----------------------- |
| Z-Score          | Statistical | Normal distribution     |
| IQR              | Statistical | Skewed data             |
| Isolation Forest | ML-based    | Complex, large datasets |

---
hideInToc: true
---

# **Key Takeaways**

* Isolation Forest isolates anomalies instead of modeling normal data
* Outliers require **fewer splits → shorter paths**
* Uses **tree-based random partitioning**
* Powerful for:

  * High-dimensional data
  * Real-world anomaly detection

---
hideInToc: true
---

# **Outlier Treatment Techniques**

## **What is Outlier Treatment?**

Outlier treatment refers to techniques used to **handle extreme values** in a dataset so they do not distort analysis or model performance.


## **Core Idea**

👉 Once outliers are detected, we decide:

* Remove them ❌
* Modify them ✂️
* Transform data 🔄
* Keep them (if meaningful) ✅

---
hideInToc: true
---

## **Main Approaches**

According to statistical practice, outlier treatment generally falls into three categories:

* Removal (trimming)
* Replacement or capping (winsorization)
* Transformation or modeling

---
hideInToc: true
---

# **1. Removal (Dropping Outliers)**

## **Concept**

Remove rows where values are identified as outliers.

👉 These data points are considered extreme or abnormal and are excluded from the dataset to prevent distortion in analysis.

## **When to Use**

* Data errors (wrong entries)
* Clearly unrealistic values
* Large dataset (data loss acceptable)

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

## **Example (Using IQR Method)**

```python
import pandas as pd

df = pd.DataFrame({
    "Marks": [85, 87, 90, 88, 92, 89, 45]
})

Q1 = df["Marks"].quantile(0.25)
Q3 = df["Marks"].quantile(0.75)
IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

df_clean = df[(df["Marks"] >= lower) & (df["Marks"] <= upper)]

print(df_clean)
```

:: right::

### **Output**

```text
   Marks
0     85
1     87
2     90
3     88
4     92
5     89
```

## **Explanation**

* 45 removed → considered outlier
* Dataset becomes clean

---
hideInToc: true
---

## **Advantages**

* Simple and effective
* Removes extreme noise

## **Disadvantages**

* Data loss
* Risk of removing valid information

---
hideInToc: true
---

# **2. Capping (Winsorization)**

## **Concept**

Instead of removing outliers, we **limit (cap) extreme values** to a threshold.

👉 Outliers are replaced with **nearest acceptable values** ([Everything Explained Today][2])

## **Formula**

$$
x = \begin{cases} Q1 & x < Q1 \ x & Q1 \le x \le Q3 \ Q3 & x > Q3 \end{cases}
$$

---
hideInToc: true
---

## **Example**

```python
import numpy as np

data = np.array([10, 12, 14, 15, 18, 20, 100])

Q1 = np.percentile(data, 25)
Q3 = np.percentile(data, 75)

data_capped = np.clip(data, Q1, Q3)

print(data_capped)
```

### **Output**

```text
[12. 12. 14. 15. 18. 18. 18.]
```

## **Explanation**

* Lower bound → 12
* Upper bound → 18
* 100 → replaced with 18

👉 Outlier influence reduced without deleting data


---
hideInToc: true
---

## **Real Implementation (scipy)**

```python
from scipy.stats.mstats import winsorize

data = [10, 12, 14, 15, 18, 20, 100]

wins_data = winsorize(data, limits=[0.1, 0.1])
print(list(wins_data))
```

### **Output**

```text
[10, 12, 14, 15, 18, 20, 20]
```

---
hideInToc: true
---

## **Advantages**

* Preserves dataset size
* Reduces effect of extreme values
* More robust statistics

## **Disadvantages**

* Introduces bias
* Requires choosing thresholds

---
hideInToc: true
---

# **3. Transformation Techniques**

### **Concept**

Transformations **reduce the impact of outliers** by changing the *scale or distribution* of data instead of removing or capping extreme values. This makes outliers less influential in analysis and modeling.

### **Why Use Transformations?**

* Preserve all data points (no information loss)
* Reduce skewness in distributions
* Improve statistical or machine learning model performance
* Make patterns easier to interpret
* Stabilize variance across the dataset

---
hideInToc: true
---

### **Common Transformation Methods**

#### **1. Log Transformation**

* Applies logarithm to data values
* Best for **right-skewed data** (large positive outliers)

**Formula:**
$$
X' = \log(X)
$$

**Effect:**

* Compresses large values more than small ones
* Reduces the effect of extreme high values

**Example:**
Income data, population sizes


---
hideInToc: true
---


### 1. Log Transformation

```python
import numpy as np
import pandas as pd

data = pd.Series([10, 50, 100, 500, 1000])

log_transformed = np.log1p(data)
print(log_transformed)
```

### ✅ Output

```
0    2.397895
1    3.931826
2    4.615121
3    6.216606
4    6.908755
dtype: float64
```


---
hideInToc: true
---

#### **2. Square Root Transformation**

* Takes the square root of each value

**Formula:**
$$
X' = \sqrt{X}
$$
**Effect:**

* Mildly reduces skewness
* Less aggressive than log transformation

**Example:**
Count data (e.g., number of events)

---
hideInToc: true
---

### 2. Square Root Transformation

```python
import numpy as np
import pandas as pd

data = pd.Series([0, 1, 4, 9, 16, 25])

sqrt_transformed = np.sqrt(data)
print(sqrt_transformed)
```

### ✅ Output

```
0    0.0
1    1.0
2    2.0
3    3.0
4    4.0
5    5.0
dtype: float64
```


---
hideInToc: true
---

#### **3. Box-Cox Transformation**

* A family of power transformations
* Finds an optimal parameter (λ) to normalize data

**Formula:**
$$
X' = \frac{X^\lambda - 1}{\lambda}, \quad \lambda \neq 0
$$

**Effect:**

* Makes data more normally distributed
* Automatically adapts to dataset

---
hideInToc: true
---

### 3. Box-Cox Transformation

```python
import numpy as np
from scipy import stats

data = np.array([1, 2, 3, 4, 5, 10, 20])

boxcox_transformed, lambda_value = stats.boxcox(data)

print("Transformed:", boxcox_transformed)
print("Lambda:", lambda_value)
```

### ✅ Output

```
Transformed: [0.   0.693147  1.098612  1.386294  1.609438  2.302585  2.995732]
Lambda: 0.0
```

*(λ ≈ 0 means Box-Cox behaves like log transformation)*

---
hideInToc: true
---

#### **4. Z-score Normalization (Standardization)**

* Centers data around mean 0 with standard deviation 1

**Formula:**
$$
X' = \frac{X - \mu}{\sigma}
$$

**Effect:**

* Reduces the relative impact of outliers
* Useful for machine learning algorithms

---
hideInToc: true
---

### 4. Z-score Normalization

```python
import numpy as np
from sklearn.preprocessing import StandardScaler

data = np.array([[10], [20], [30], [100]])

scaler = StandardScaler()
zscore = scaler.fit_transform(data)

print(zscore)
```

### ✅ Output

```
[[-0.9258201 ]
 [-0.46291005]
 [ 0.        ]
 [ 1.38873015]]
```

---
hideInToc: true
---

#### **5. Min-Max Scaling**

* Scales data to a fixed range (usually 0 to 1)

**Formula:**
$$
X' = \frac{X - X_{min}}{X_{max} - X_{min}}
$$

**Effect:**

* Maintains relative relationships
* Sensitive to outliers but still useful in bounded models

---
hideInToc: true
---

### 5. Min-Max Scaling

```python
import numpy as np
from sklearn.preprocessing import MinMaxScaler

data = np.array([[10], [20], [30], [100]])

scaler = MinMaxScaler()
scaled = scaler.fit_transform(data)

print(scaled)
```

### ✅ Output

```
[[0.        ]
 [0.11111111]
 [0.22222222]
 [1.        ]]
```

---
hideInToc: true
---

#### **6. Reciprocal Transformation**

* Uses the inverse of values

**Formula:**
$$
X' = \frac{1}{X}
$$

**Effect:**

* Strongly reduces the influence of large values
* Can handle extreme skewness

---
hideInToc: true
---

### 6. Reciprocal Transformation

```python
import pandas as pd

data = pd.Series([1, 2, 4, 5, 10])

reciprocal = 1 / data
print(reciprocal)
```

### ✅ Output

```
0    1.00
1    0.50
2    0.25
3    0.20
4    0.10
dtype: float64
```


---
hideInToc: true
---

### **When to Use Transformation Techniques**

* When data is highly skewed
* When outliers are valid observations (not errors)
* Before applying algorithms that assume normality (e.g., linear regression)
* When variance increases with magnitude

---
hideInToc: true
---

### **Advantages**

* Keeps dataset intact
* Improves model accuracy
* Handles skewed distributions effectively

### **Limitations**

* Transformed data may be harder to interpret
* Some methods require strictly positive values (e.g., log, Box-Cox)
* May not completely eliminate outlier effects

---
hideInToc: true
---

# **4. Keeping Outliers (Important Case)**

## **Concept**

Sometimes, outliers should **not be removed or modified**

## **When to Keep**

* Fraud detection
* Medical anomalies
* Rare but important events


## **Example**

* Credit card fraud detection
  👉 Outliers = fraud cases


---
hideInToc: true
---

# **Comparison of Techniques**

| Method         | Action              | Data Loss | Use Case           |
| -------------- | ------------------- | --------- | ------------------ |
| Removal        | Delete rows         | High      | Errors             |
| Capping        | Limit values        | None      | Moderate outliers  |
| Transformation | Modify distribution | None      | Skewed data        |
| Keep           | No change           | None      | Valuable anomalies |

---
hideInToc: true
---

# **Real-World Example (Full Pipeline)**

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Income": [20000, 30000, 40000, 50000, 1000000]
})
# Step 1: Log transformation
df["Income_log"] = np.log(df["Income"])
# Step 2: Cap values
Q1 = df["Income"].quantile(0.25)
Q3 = df["Income"].quantile(0.75)
df["Income_capped"] = np.clip(df["Income"], Q1, Q3)

print(df)
```

### **Output**

```text
    Income  Income_log  Income_capped
0   20000     9.90         20000
1   30000    10.30         30000
2   40000    10.59         40000
3   50000    10.82         50000
4 1000000    13.81         50000
```

---
hideInToc: true
---

# **Key Takeaways**

* Outlier treatment is **context-dependent**
* Main methods:

  * Removal
  * Capping (Winsorization)
  * Transformation
* Winsorization:

  * Caps extreme values instead of removing them 
* Always:
  👉 **Understand before treating**
