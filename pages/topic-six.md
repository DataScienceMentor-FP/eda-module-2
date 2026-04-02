# **Reproducible Cleaning Pipelines**

## **What is a Data Cleaning Pipeline?**

A data cleaning pipeline is a **structured sequence of steps applied to raw data to transform it into clean, analysis-ready data**.

## **Definition**

A reproducible cleaning pipeline is a **repeatable, consistent, and well-documented workflow** that ensures:

* Same input → Same output
* Anyone can rerun the process and get identical results

👉 Reproducibility means *“you (or someone else) can rerun the code later and get the same result”* 

---
hideInToc: true
---

## **Why Reproducible Pipelines are Important**

* Ensures **consistency across runs**
* Enables **team collaboration**
* Helps in **debugging and auditing**
* Critical for **production systems and ML pipelines**

👉 In real-world projects, data cleaning is not a one-time step — it must be **repeatable and automated** 

---
hideInToc: true
---

# **Core Idea: Think in Pipelines**

Instead of writing random cleaning code, structure your workflow into stages:

## **Typical Pipeline Structure**

1. Data Ingestion
2. Data Cleaning
3. Feature Engineering
4. Output / Export

👉 This structured approach improves clarity and maintainability ([learncodepro.com][1])

---
hideInToc: true
---

# **1. Writing Reusable Functions**

## **Concept**

Break data cleaning (or any programming task) into **small, focused, reusable functions**.
Each function should ideally handle **one specific responsibility**—for example, removing null values, formatting text, or standardizing dates.

### **Why?**

* **Improves readability**

* **Enables reuse**

* **Easier debugging**

* **Enhances maintainability**

* **Supports scalability**

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

## **Example**

```python
import pandas as pd

def remove_nulls(df):
    return df.dropna()

def convert_types(df):
    df["age"] = pd.to_numeric(df["age"], errors="coerce")
    return df

def clean_data(df):
    df = remove_nulls(df)
    df = convert_types(df)
    return df
# Usage
df = pd.DataFrame({
    "name": ["A", "B", "C"],
    "age": ["25", "30", "invalid"]
})

cleaned = clean_data(df)
print(cleaned)
```

:: right ::

### **Output**

```text
  name   age
0    A  25.0
1    B  30.0
```

### **Explanation**

* Each function performs **one task**
* `clean_data()` acts as a **pipeline controller**

👉 Modularization improves maintainability ([geeksforgeeks.org][3])

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

# **2. Avoiding Hardcoding**

## **Problem**
Hardcoding values makes pipelines:
* Rigid
* Difficult to reuse

### **Bad Practice**

```python
df = pd.read_csv("data_2025.csv")
```

### **Good Practice**

```python
FILE_PATH = "data_2025.csv"

df = pd.read_csv(FILE_PATH)
```
:: right ::

### **Explanation**

* Use variables/config
* Makes pipeline flexible

👉 Parameterization improves reproducibility

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

# **3. Creating a Complete Pipeline Function**

## **Example**

```python
def cleaning_pipeline(df):
    df = df.copy()
    # Remove missing values
    df = df.dropna()
    # Convert types
    df["age"] = pd.to_numeric(df["age"], errors="coerce")
    # Remove duplicates
    df = df.drop_duplicates()    
    return df
# Sample Data
df = pd.DataFrame({
    "name": ["A", "B", "B"],
    "age": ["25", "invalid", "invalid"]
})

cleaned = cleaning_pipeline(df)
print(cleaned)
```

:: right ::

### **Output**

```text
  name   age
0    A  25.0
```

### **Explanation**

* Pipeline applies multiple steps sequentially
* Always returns clean dataset

---
hideInToc: true
---

# **4. Using Method Chaining (Advanced Pipeline)**

## **Concept**

Chain multiple operations in a **single readable flow**

### **Example**

```python
df = (df
      .dropna()
      .assign(age=lambda x: pd.to_numeric(x["age"], errors="coerce"))
      .drop_duplicates()
     )

print(df)
```

### **Explanation**

* Each step flows into the next
* Cleaner and more readable

👉 Method chaining is a recommended pandas practice

---
hideInToc: true
---

# **5. Using `.pipe()` for Custom Functions**

## **Concept**

Integrate custom functions into pipelines

### **Example**

```python
def clean_age(df):
    df["age"] = pd.to_numeric(df["age"], errors="coerce")
    return df

df = (df
      .dropna()
      .pipe(clean_age)
     )

print(df)
```

### **Explanation**

* `.pipe()` allows inserting custom logic
* Keeps pipeline readable

---
hideInToc: true
---

# **6. Validation in Pipelines**

## **Concept**

Always validate after cleaning

### **Example**

```python
assert df["age"].isnull().sum() == 0
```

### **Explanation**

* Ensures no missing values remain
* Prevents silent errors

👉 Validation ensures data quality ([Calmops][5])

---
hideInToc: true
---

# **7. Logging Changes**

## **Concept**

Track what changes were made

### **Example**

```python
log = {
    "rows_before": len(df),
    "rows_after": len(cleaned)
}

print(log)
```

### **Explanation**

* Helps debugging
* Useful for auditing

---
hideInToc: true
---

# **8. Preserve Raw Data**

## **Best Practice**

```python
df_original = df.copy()
```

## **Why?**

* Prevents data loss
* Allows rollback

👉 Always keep original dataset safe

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

# **9. Full Real-World Pipeline Example**

```python
import pandas as pd

def cleaning_pipeline(df):
    df = df.copy()
    # Step 1: Remove nulls
    df = df.dropna()
    # Step 2: Convert types
    df["age"] = pd.to_numeric(df["age"], errors="coerce")
    # Step 3: Remove duplicates
    df = df.drop_duplicates()
    return df
# Raw Data
df = pd.DataFrame({
    "name": ["Alice", "Bob", "Bob", None],
    "age": ["25", "30", "30", "22"]
})
cleaned = cleaning_pipeline(df)

print(cleaned)
```

:: right ::

### **Output**

```text
    name   age
0  Alice  25.0
1    Bob  30.0
```

---
hideInToc: true
---

# **Best Practices Summary**

### **1. Prefer Vectorization**
* Avoid loops
### **2. Optimize Data Types**
* Use smaller types

### **3. Avoid `.apply()` When Possible**
* Use built-in operations

### **4. Reduce Memory Usage**
* Use category types
* Process in chunks

### **5. Avoid Redundant Computation**
* Store intermediate results
### **6. Use Built-in Functions**
* `groupby()`, `merge()`, etc.

---
hideInToc: true
---

# **Key Takeaways**

* Performance = **speed + memory efficiency**
* Vectorization is the most important optimization
* Loops are slow due to Python overhead
* Always:
  👉 think in terms of **column operations, not row operations**
