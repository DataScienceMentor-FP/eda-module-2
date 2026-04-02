# **Date-Time Fundamentals**

## **What is Date-Time Data?**

Date-Time data represents **temporal information**, i.e., data related to:
* Dates → (year, month, day)
* Time → (hour, minute, second)
* Combined → timestamp

Date-Time is a **data type used to represent time-based information**, allowing systems to:
* Track events
* Analyze trends over time
* Perform time-based calculations

---
hideInToc: true
---

# **Why Date-Time is Important in Data Analysis**

Date-time plays a critical role in real-world datasets such as:

* Financial data → transactions, stock prices
* Sales data → order dates, seasonal trends
* Web analytics → user activity timestamps

👉 Time-based analysis helps in identifying **patterns, trends, and seasonality** ([DATATWEETS][2])


## **Key Insight**

Without converting data into proper datetime format:

* You **cannot extract time components**
* You **cannot perform time-based filtering**
* You **cannot compute time differences**

---
hideInToc: true
---

# **Types of Date-Time Representations**

## **1. Date**

Represents only the calendar date.

```python
from datetime import date

d = date(2025, 3, 31)
print(d)
```

### **Output**

```text
2025-03-31
```

---
hideInToc: true
---


## **2. Time**

Represents only time of the day.

```python
from datetime import time

t = time(14, 30, 0)
print(t)
```

### **Output**

```text
14:30:00
```

---
hideInToc: true
---


## **3. Datetime (Timestamp)**

Represents both date and time.

```python
from datetime import datetime

dt = datetime(2025, 3, 31, 14, 30, 0)
print(dt)
```

### **Output**

```text
2025-03-31 14:30:00
```

---
hideInToc: true
---


## **4. Pandas Timestamp**

Pandas uses optimized datetime objects.

```python
import pandas as pd

ts = pd.Timestamp("2025-03-31 14:30:00")
print(ts)
```

### **Output**

```text
2025-03-31 14:30:00
```

👉 Pandas `Timestamp` behaves like Python datetime but is optimized for data analysis ([Pandas][1])

---
hideInToc: true
---

# **Common Date-Time Problems in Real Datasets**

### **1. Dates Stored as Strings**

```python
df = pd.DataFrame({
    "date": ["2025-01-01", "2025-02-01"]
})
```

* Problem:
  * Cannot extract year/month
  * Cannot filter properly

---
hideInToc: true
---

### **2. Multiple Date Formats**

Examples:
  * `"01-02-2025"`
  * `"2025/02/01"`
  * `"Feb 1, 2025"`

👉 Causes parsing errors


### **3. Missing or Invalid Dates**

* `"NaN"`
* `"invalid_date"`

👉 Breaks transformations


### **4. Timezone Issues**

* Same timestamp → different timezones
* Leads to incorrect analysis

---
hideInToc: true
---


# **Converting to Datetime (Core Operation)**

## **Method: `pd.to_datetime()`**

### **Definition**

`pd.to_datetime()` converts data into pandas datetime format.

### **Syntax**

```python
pd.to_datetime(arg, errors='raise', format=None)
```

---
hideInToc: true
---

### **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "date": ["2025-01-01", "2025-02-01"]
})
df["date"] = pd.to_datetime(df["date"])

print(df)
print(df.dtypes)
```

### **Output**

```text
        date
0 2025-01-01
1 2025-02-01

date    datetime64[ns]
dtype: object
```

### **Explanation**

* Converted from string → datetime
* Enables time-based operations

---
hideInToc: true
---

# **Handling Errors During Conversion**

## **Using `errors='coerce'`**

```python
df = pd.DataFrame({
    "date": ["2025-01-01", "invalid"]
})
df["date"] = pd.to_datetime(df["date"], errors="coerce")

print(df)
```

### **Output**

```text
        date
0 2025-01-01
1        NaT
```

### **Explanation**

* Invalid values → converted to `NaT` (Not a Time)
* Prevents crashes

---
hideInToc: true
---

# **Datetime Format Specification**

## **Why Format Matters**

Specifying format improves:

* Accuracy
* Performance

### **Example**

```python
df = pd.DataFrame({
    "date": ["31-03-2025", "01-04-2025"]
})
df["date"] = pd.to_datetime(df["date"], format="%d-%m-%Y")

print(df)
```

#### **Output**

```text
        date
0 2025-03-31
1 2025-04-01
```

---
hideInToc: true
---

# **Extracting Date Components**

## **Using `.dt` Accessor**

### **Definition**

* `.dt` is a **special accessor** in Pandas for **datetime-like data** (`datetime64[ns]`, `timedelta`, `Period`)
* It allows you to **extract, manipulate, and analyze** components of dates and times in a Series

### **Capabilities**

* **Extract individual components**:

  * `year`, `month`, `day`
  * `hour`, `minute`, `second`
* **Access derived properties**:

  * `dayofweek`, `day_name()`, `quarter`

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31", "2025-04-01"])
})

df["year"] = df["date"].dt.year
df["month"] = df["date"].dt.month
df["day"] = df["date"].dt.day

print(df)
```

### **Output**

```text
        date  year  month  day
0 2025-03-31  2025      3   31
1 2025-04-01  2025      4    1
```

#### **Additional Components**

* `.dt.hour`
* `.dt.minute`
* `.dt.dayofweek`
* `.dt.quarter`

---
hideInToc: true
---

## **Date Arithmetic (Time Calculations)**

Date arithmetic allows you to **perform mathematical operations on datetime values** to calculate differences, shift dates, or measure durations. In Pandas, datetime objects can be **added or subtracted like numbers**.

### **Uses**

* Measure **time intervals** (e.g., days between two dates)
* Shift dates forward or backward (e.g., add 7 days)
* Calculate **durations** (e.g., how long an event lasted)

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "start": pd.to_datetime(["2025-01-01"]),
    "end": pd.to_datetime(["2025-01-10"])
})
df["days"] = (df["end"] - df["start"]).dt.days

print(df)
```

### **Output**

```text
       start        end  days
0 2025-01-01 2025-01-10     9
```

### **Explanation**

* Subtract dates → returns `timedelta`
* `.dt.days` extracts number of days

👉 Useful for duration analysis (delivery time, tenure, etc.) ([DATATWEETS][2])

---
hideInToc: true
---

# **Creating Date Ranges**

## **Method: `pd.date_range()`**

### **Example**

```python
import pandas as pd

dates = pd.date_range(start="2025-01-01", end="2025-01-05")

print(dates)
```

#### **Output**

```text
DatetimeIndex(['2025-01-01', '2025-01-02',
               '2025-01-03', '2025-01-04',
               '2025-01-05'],
              dtype='datetime64[ns]', freq='D')
```

#### **Explanation**

* Generates continuous date sequence
* Useful for time-series data

---
hideInToc: true
---

# **Filtering by Date**

### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-01-01", "2025-02-01", "2025-03-01"])
})

filtered = df[df["date"] > "2025-01-31"]

print(filtered)
```

#### **Output**

```text
        date
1 2025-02-01
2 2025-03-01
```

### **Explanation**

* Dates can be compared like numbers
* Enables range filtering

---
hideInToc: true
---

# **Key Takeaways**

* Date-time is a **critical data type in real-world datasets**
* Always convert using:

  * `pd.to_datetime()`
* Use `.dt` for:

  * extracting components
* Supports:

  * arithmetic operations
  * filtering
  * time-based analysis
* Essential for:
  👉 time-series analysis, trend detection, forecasting

---
hideInToc: true
---

# **Parsing Dates**

## **What is Date Parsing?**

* Date parsing converts **raw date strings** into structured **datetime objects** suitable for analysis.

## **Definition**

* It transforms **text-based date representations** into a standardized format (`datetime64[ns]` in Pandas).
* Ensures dates from inconsistent or messy raw data become **machine-readable and consistent**.

---
hideInToc: true
---

## **Why Date Parsing is Important**

* Enables **date filtering and sorting**
* Allows **time-based calculations**
* Prevents **incorrect interpretation of dates**

👉 Without proper parsing, `"01-02-2025"` could mean:

* 1st Feb OR
* 2nd Jan

---
hideInToc: true
---

# **Core Method: `pd.to_datetime()`**

## **Definition**

`pd.to_datetime()` is the primary function used to **parse and convert date strings into datetime objects**

### **Syntax**

```python
pd.to_datetime(arg, format=None, errors='raise', dayfirst=False)
```

### **Key Parameters**

* `arg` → input data (column, list, string)
* `format` → specify exact format
* `errors` → handle invalid values
* `dayfirst` → interpret day first (useful for Indian formats)

---
hideInToc: true
---

# **1. Basic Date Parsing**

### **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "date": ["2025-01-01", "2025-02-15"]
})
df["parsed"] = pd.to_datetime(df["date"])

print(df)
```

### **Output**

```text
        date     parsed
0 2025-01-01 2025-01-01
1 2025-02-15 2025-02-15
```

### **Explanation**

* Converts string → datetime
* Automatically detects format

---
hideInToc: true
---

# **2. Parsing Multiple Date Formats**

## **Problem**

Real-world data often contains mixed formats:

```text
"2025-01-01"
"01/02/2025"
"March 5, 2025"
```

---
hideInToc: true
---


### **Example**

```python
df = pd.DataFrame({
    "date": ["2025-01-01", "01/02/2025", "March 5, 2025"]
})

df["parsed"] = pd.to_datetime(df["date"])

print(df)
```

### **Output**

```text
             date     parsed
0      2025-01-01 2025-01-01
1      01/02/2025 2025-01-02
2  March 5, 2025  2025-03-05
```

### **Explanation**

* Pandas intelligently infers formats
* However, ambiguity may arise

---
hideInToc: true
---

# **3. Specifying Date Format (Best Practice)**

## **Why Use `format`?**

* Faster parsing
* Avoids ambiguity
* Ensures correctness

---
hideInToc: true
---


## **Common Format Codes**
| Code | Meaning       |
| ---- | ------------- |
| `%Y` | Year (2025)   |
| `%m` | Month (01–12) |
| `%d` | Day (01–31)   |
| `%H` | Hour          |
| `%M` | Minute        |
| `%S` | Second        |

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "date": ["31-03-2025", "01-04-2025"]
})

df["parsed"] = pd.to_datetime(df["date"], format="%d-%m-%Y")

print(df)
```

### **Output**

```text
        date     parsed
0 31-03-2025 2025-03-31
1 01-04-2025 2025-04-01
```

### **Explanation**

* `%d-%m-%Y` ensures correct interpretation
* Prevents misreading

---
hideInToc: true
---

# **4. Handling Ambiguous Dates (`dayfirst`)**

## **Problem**

Dates like `"01-02-2025"` are ambiguous.

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "date": ["01-02-2025"]
})

df["parsed"] = pd.to_datetime(df["date"], dayfirst=True)

print(df)
```

### **Output**

```text
        date     parsed
0 01-02-2025 2025-02-01
```

### **Explanation**

* `dayfirst=True` → interprets as DD-MM-YYYY
* Important for Indian/European datasets

---
hideInToc: true
---

# **5. Handling Errors in Parsing**

## **Problem**

Invalid dates can break code.

## **Solution: `errors` parameter**

### **Options**

* `'raise'` → error (default)
* `'coerce'` → invalid → NaT
* `'ignore'` → keep original

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "date": ["2025-01-01", "invalid"]
})

df["parsed"] = pd.to_datetime(df["date"], errors="coerce")

print(df)
```

### **Output**

```text
        date     parsed
0 2025-01-01 2025-01-01
1    invalid        NaT
```

### **Explanation**

* `"invalid"` → converted to `NaT`
* Prevents pipeline failure

---
hideInToc: true
---

# **6. Parsing Dates with Time**

### **Example**

```python
df = pd.DataFrame({
    "datetime": ["2025-03-31 14:30:00", "2025-04-01 10:15:00"]
})

df["parsed"] = pd.to_datetime(df["datetime"])

print(df)
```

### **Output**

```text
              datetime              parsed
0 2025-03-31 14:30:00 2025-03-31 14:30:00
1 2025-04-01 10:15:00 2025-04-01 10:15:00
```

### **Explanation**

* Handles both date and time automatically

---
hideInToc: true
---

# **7. Parsing Unix Timestamps**

## **Definition**

Unix timestamp = number of seconds since Jan 1, 1970

### **Example**

```python
df = pd.DataFrame({
    "timestamp": [1700000000]
})
df["parsed"] = pd.to_datetime(df["timestamp"], unit="s")
print(df)
```

#### **Output**

```text
    timestamp              parsed
0  1700000000 2023-11-14 22:13:20
```

### **Explanation**

* `unit="s"` → seconds
* Converts numeric → datetime

---
hideInToc: true
---

# **8. Extracting After Parsing**

### **Example**

```python
df = pd.DataFrame({
    "date": ["2025-03-31"]
})
df["date"] = pd.to_datetime(df["date"])
df["month"] = df["date"].dt.month

print(df)
```

#### **Output**

```text
        date  month
0 2025-03-31      3
```

### **Explanation**

* Parsing enables `.dt` operations

---
hideInToc: true
---

# **Real-World Example (Mixed Data Cleaning)**

```python
import pandas as pd

df = pd.DataFrame({
    "date": ["31-03-2025", "2025/04/01", "invalid", "01-05-2025"]
})

df["parsed"] = pd.to_datetime(df["date"], dayfirst=True, errors="coerce")

print(df)
```

### **Output**

```text
        date     parsed
0 31-03-2025 2025-03-31
1 2025/04/01 2025-04-01
2    invalid        NaT
3 01-05-2025 2025-05-01
```

---
hideInToc: true
---

# **Best Practices for Date Parsing**

### **1. Always Inspect Data First**
  * Check formats before parsing

### **2. Use `format` When Possible**
  * Faster and safer

### **3. Handle Errors Explicitly**
  * Use `errors='coerce'`

### **4. Use `dayfirst=True` Carefully**
  * Important for regional formats

### **5. Validate Output**

```python
df["parsed"].isnull().sum()
```

---
hideInToc: true
---

# **Key Takeaways**

* Date parsing converts **raw strings → datetime objects**
* Use:

  * `pd.to_datetime()`
* Handle:

  * multiple formats
  * invalid values
* Important parameters:

  * `format`
  * `errors`
  * `dayfirst`
* Essential for:
  👉 any time-based analysis

---
hideInToc: true
---

# **5.3 Date Components Extraction**

### **What is Date Components Extraction?**

Date Components Extraction is the process of **breaking down a datetime column into its individual parts** such as:

* Year
* Month
* Day
* Hour
* Weekday

It refers to extracting **granular temporal features from datetime data** using pandas, enabling deeper analysis and feature engineering.

👉 Once data is converted into datetime format, you can access its components using the **`.dt` accessor**

---
hideInToc: true
---

## **Why is Date Components Extraction Important?**

* Enables **time-based analysis**
* Helps in **feature engineering for ML models**
* Identifies patterns like:

  * Monthly sales trends
  * Weekend vs weekday behavior
  * Seasonal effects

👉 Raw datetime alone is not enough — extracting components makes data **analytically useful**

---
hideInToc: true
---

# **Core Concept: `.dt` Accessor**

### **Definition**

`.dt` is a pandas accessor used to **extract datetime properties from a Series**

### **Syntax**

```python
df["column"].dt.component
```

### **Requirement**

👉 The column must be in **datetime format (`datetime64[ns]`)**

---
hideInToc: true
---

### **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "date": ["2025-03-31", "2025-04-01"]
})
df["date"] = pd.to_datetime(df["date"])
df["year"] = df["date"].dt.year

print(df)
```

### **Output**

```text
        date  year
0 2025-03-31  2025
1 2025-04-01  2025
```

### **Explanation**

* `.dt.year` extracts year from datetime
* Works vectorized across entire column

---
hideInToc: true
---

# **1. Extracting Basic Components**

## **Common Attributes**

| Attribute   | Description |
| ----------- | ----------- |
| `.dt.year`  | Year        |
| `.dt.month` | Month       |
| `.dt.day`   | Day         |

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31", "2025-04-15"])
})

df["year"] = df["date"].dt.year
df["month"] = df["date"].dt.month
df["day"] = df["date"].dt.day

print(df)
```


### **Output**

```text
        date  year  month  day
0 2025-03-31  2025      3   31
1 2025-04-15  2025      4   15
```

### **Explanation**

* Extracts individual components for analysis
* Useful for grouping and aggregation


---
hideInToc: true
---

# **2. Extracting Time Components**

## **Attributes**

| Attribute    | Description |
| ------------ | ----------- |
| `.dt.hour`   | Hour        |
| `.dt.minute` | Minute      |
| `.dt.second` | Second      |


---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "datetime": pd.to_datetime([
        "2025-03-31 14:30:45",
        "2025-04-01 09:15:10"
    ])
})

df["hour"] = df["datetime"].dt.hour
df["minute"] = df["datetime"].dt.minute

print(df)
```

### **Output**

```text
              datetime  hour  minute
0 2025-03-31 14:30:45    14      30
1 2025-04-01 09:15:10     9      15
```



### **Explanation**

* Useful for analyzing:
  * peak hours
  * time-based trends

---
hideInToc: true
---


# **3. Extracting Day-Based Features**

## **Attributes**

| Attribute            | Description          |
| -------------------- | -------------------- |
| `.dt.dayofweek`      | Day index (0=Monday) |
| `.dt.day_name()`     | Day name             |
| `.dt.is_month_end`   | Boolean flag         |
| `.dt.is_month_start` | Boolean flag         |


---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31", "2025-04-01"])
})

df["day_of_week"] = df["date"].dt.dayofweek
df["day_name"] = df["date"].dt.day_name()

print(df)
```

### **Output**

```text
        date  day_of_week day_name
0 2025-03-31            0   Monday
1 2025-04-01            1  Tuesday
```

### **Explanation**

* Monday = 0
* Helps identify weekday patterns


---
hideInToc: true
---

# **4. Extracting Advanced Components**

## **Attributes**

| Attribute       | Description                                        |
| --------------- | -------------------------------------------------- |
| `.dt.quarter`   | Quarter (1–4)                                      |
| `.dt.week`      | Week number (deprecated → use `.dt.isocalendar()`) |
| `.dt.dayofyear` | Day of year                                        |


---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31", "2025-12-31"])
})

df["quarter"] = df["date"].dt.quarter
df["day_of_year"] = df["date"].dt.dayofyear

print(df)
```

### **Output**

```text
        date  quarter  day_of_year
0 2025-03-31        1           90
1 2025-12-31        4          365
```

### **Explanation**

* Quarter helps in business analysis
* Day of year useful for seasonal trends


---
hideInToc: true
---

# **5. Extracting Week Information**

## **Modern Approach**

```python
df["week"] = df["date"].dt.isocalendar().week
```


### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31"])
})
df["week"] = df["date"].dt.isocalendar().week

print(df)
```

### **Output**

```text
        date  week
0 2025-03-31    14
```

### **Explanation**

* ISO standard week numbering
* Preferred over deprecated `.dt.week`

---
hideInToc: true
---

# **6. Feature Engineering from Dates**

## **Concept**

Creating new meaningful features from datetime columns.


### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-29", "2025-03-31"])
})
df["is_weekend"] = df["date"].dt.dayofweek >= 5

print(df)
```

### **Output**

```text
        date  is_weekend
0 2025-03-29        True
1 2025-03-31       False
```

### **Explanation**

* Saturday (5), Sunday (6) → weekend
* Useful in behavioral analysis

---
hideInToc: true
---

# **7. Combining Multiple Components**

### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31"])
})
df["year_month"] = df["date"].dt.to_period("M")

print(df)
```

### **Output**

```text
        date year_month
0 2025-03-31    2025-03
```

### **Explanation**

* Creates aggregated time feature
* Useful for grouping

---
hideInToc: true
---

# **Common Errors**

## ❌ Using `.dt` on non-datetime

```python
df["date"].dt.year  # ERROR
```

✔ Fix:

```python
df["date"] = pd.to_datetime(df["date"])
```

## ❌ Missing values (NaT)

```python
df["date"].dt.year
```

✔ Fix:

```python
df["date"].fillna(pd.Timestamp("2000-01-01"))
```


---
hideInToc: true
---

# **Key Takeaways**

* `.dt` accessor is essential for extracting datetime components
* Categories:

  * Basic → year, month, day
  * Time → hour, minute
  * Advanced → quarter, week
* Enables:

  * Feature engineering
  * Time-based analysis
* Critical for:
  👉 Machine learning & trend analysis

---
hideInToc: true
---

# **Timezone Handling**

## **What is Timezone Handling?**

* Timezone handling manages and converts **datetime values across different geographical time zones**.

## **Definition**

* Ensures datetime data:

  * Represents the **correct real-world time**
  * Remains consistent across **different regions and systems**

### **Use Cases**

* Global applications
* Distributed systems
* Multi-region datasets

---
hideInToc: true
---

# **Why Timezone Handling is Important**

* Same timestamp can represent **different actual times** in different regions
* Prevents **incorrect analysis**
* Ensures **data consistency across systems**

👉 Example:

* `2025-03-31 10:00` in India ≠ `2025-03-31 10:00` in USA


---
hideInToc: true
---

# **Core Concept: Naive vs Aware Timestamps**

## **1. Naive Timestamp**

### **Definition**

A datetime without timezone information.

### **Example**

```python
import pandas as pd

ts = pd.Timestamp("2025-03-31 10:00:00")
print(ts)
```

### **Output**

```text
2025-03-31 10:00:00
```

### **Explanation**

* No timezone attached
* Ambiguous → we don’t know where this time belongs

---
hideInToc: true
---

## **2. Aware Timestamp**

### **Definition**

A datetime that includes timezone information.

### **Example**

```python
ts = pd.Timestamp("2025-03-31 10:00:00", tz="UTC")
print(ts)
```

### **Output**

```text
2025-03-31 10:00:00+00:00
```

### **Explanation**

* Includes timezone offset
* Represents an **exact global moment**

👉 Called **timezone-aware** ([DataScientYst - Data Science Simplified][1])


---
hideInToc: true
---

# **Key Difference**

| Feature       | Naive   | Aware |
| ------------- | ------- | ----- |
| Timezone info | ❌ No    | ✅ Yes |
| Ambiguity     | High    | None  |
| Recommended   | ❌ Avoid | ✅ Use |


---
hideInToc: true
---

# **1. Localizing Timezone (`tz_localize`)**

## **Concept**

Assign a timezone to a **naive timestamp**

## **Definition**

`tz_localize()` converts naive datetime → timezone-aware **without changing time values**

👉 It only **adds timezone label**, not shifting time ([Runebook][2])


---
hideInToc: true
---

### **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31 10:00:00"])
})

df["localized"] = df["date"].dt.tz_localize("Asia/Kolkata")

print(df)
```

### **Output**

```text
                 date                localized
0 2025-03-31 10:00:00 2025-03-31 10:00:00+05:30
```

### **Explanation**

* Time remains `10:00`
* Added timezone `+05:30`

👉 Used when you **know the original timezone**


---
hideInToc: true
---

# **2. Converting Timezone (`tz_convert`)**

## **Concept**

Convert from one timezone → another

## **Definition**

`tz_convert()` changes timezone and **adjusts the time accordingly**

👉 Keeps the same moment, changes display time ([Runebook][3])


---
hideInToc: true
---

### **Example**

```python
df["converted"] = df["localized"].dt.tz_convert("UTC")

print(df)
```

### **Output**

```text
                 localized               converted
0 2025-03-31 10:00:00+05:30 2025-03-31 04:30:00+00:00
```

### **Explanation**

* IST → UTC
* Time shifted from 10:00 → 04:30

---
hideInToc: true
---

# **Important Rule**

| Scenario                 | Method          |
| ------------------------ | --------------- |
| Naive → Assign timezone  | `tz_localize()` |
| Aware → Convert timezone | `tz_convert()`  |


---
hideInToc: true
---

# **3. Complete Workflow (Real-World)**

### **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "date": ["2025-03-31 10:00:00"]
})
# Step 1: Convert to datetime
df["date"] = pd.to_datetime(df["date"])
# Step 2: Localize (assume IST)
df["ist"] = df["date"].dt.tz_localize("Asia/Kolkata")
# Step 3: Convert to UTC
df["utc"] = df["ist"].dt.tz_convert("UTC")

print(df)
```

### **Output**

```text
                 date                  ist                  utc
0 2025-03-31 10:00:00 2025-03-31 10:00:00+05:30 2025-03-31 04:30:00+00:00
```


---
hideInToc: true
---

# **4. Handling Multiple Timezones in Data**

### **Example**

```python
df = pd.DataFrame({
    "date": pd.to_datetime(["2025-03-31 10:00:00"])
})
df["utc"] = df["date"].dt.tz_localize("UTC")
df["india"] = df["utc"].dt.tz_convert("Asia/Kolkata")

print(df)
```

### **Output**

```text
                 date                  utc                 india
0 2025-03-31 10:00:00 2025-03-31 10:00:00+00:00 2025-03-31 15:30:00+05:30
```


---
hideInToc: true
---

# **5. Removing Timezone Information**

## **Concept**

Convert aware → naive

### **Example**

```python
df["naive"] = df["utc"].dt.tz_localize(None)
print(df)
```

### **Output**

```text
                 utc               naive
0 2025-03-31 10:00:00+00:00 2025-03-31 10:00:00
```

### **Explanation**

* Removes timezone
* Useful when exporting data


---
hideInToc: true
---

# **6. Common Errors in Timezone Handling**

## ❌ Mixing Naive and Aware

```python
df1["date"] > df2["date"]
```

👉 Error: Cannot compare

## ❌ Using `tz_convert()` on Naive Data

```python
df["date"].dt.tz_convert("UTC")  # ERROR
```

✔ Fix:

```python
df["date"].dt.tz_localize("UTC").dt.tz_convert("Asia/Kolkata")
```

---
hideInToc: true
---

# **7. Best Practices**

### **1. Always Convert to UTC Internally**

* Standard for global systems

### **2. Store Timezone Information**

* Avoid naive timestamps

### **3. Use Local Time Only for Display**

* Convert at presentation layer

### **4. Be Careful with DST (Daylight Saving Time)**

* Can create ambiguous timestamps ([Runebook][2])

### **5. Validate Timezones Early**

```python
df["date"].dt.tz
```

---
hideInToc: true
---

# **Key Takeaways**

* Two types:

  * Naive → no timezone
  * Aware → timezone included
* Key functions:

  * `tz_localize()` → assign timezone
  * `tz_convert()` → change timezone
* Always:
  👉 Localize → then Convert
* Best practice:
  👉 Work in UTC internally


---
hideInToc: true
---

# **Resampling & Time Series Basics**

## **What is Time Series Data?**

Time series data is a sequence of data points **indexed by time**, where observations are recorded at regular or irregular intervals.

A time series is **temporally ordered data**, meaning:

* Each data point is associated with a timestamp
* Order of data matters

👉 Examples:
* Daily sales
* Hourly temperature
* Stock prices

Time series data is widely used to **analyze trends, patterns, and seasonality over time** 


---
hideInToc: true
---


# **Key Characteristics of Time Series**

* **Temporal ordering** → order matters
* **Frequency** → daily, monthly, hourly
* **Trend & seasonality** → patterns over time


---
hideInToc: true
---

# **What is Resampling?**

## **Definition**

Resampling is the process of **changing the frequency of time series data**.

👉 Example:

* Daily → Monthly
* Hourly → Daily

Resampling groups data into new time intervals and applies aggregation or filling methods 


---
hideInToc: true
---

# **Types of Resampling**

## **1. Downsampling**

### **Definition**

Downsampling is the process of **reducing the frequency of time-series data** by grouping observations into larger time intervals and applying aggregation functions.

* Converts fine-grained data (e.g., seconds or minutes) into coarser intervals (e.g., hours, days, months)
* In Pandas, commonly done using **`resample()`** along with aggregation functions like `sum()`, `mean()`, or `max()`

---
hideInToc: true
---

### **Example**

Daily → Monthly

```python
import pandas as pd

dates = pd.date_range("2025-01-01", periods=5, freq="D")
df = pd.DataFrame({
    "date": dates,
    "sales": [100, 200, 150, 300, 250]
})
df.set_index("date", inplace=True)
monthly = df.resample("M").sum()

print(monthly)
```

#### **Output**

```text
            sales
2025-01-31    1000
```

#### **Explanation**

* All daily values are summed into one monthly value
* Used for summarizing data


---
hideInToc: true
---

# **2. Upsampling**

### **Definition**

Upsampling is the process of **increasing the frequency of time-series data** by adding new time points between existing observations.

* Expands the timeline instead of aggregating data
* Converts coarser intervals (e.g., daily) into finer intervals (e.g., hourly)
* In Pandas, typically done using **`resample()`** or **`asfreq()`**

---
hideInToc: true
---

### **Example**

Daily → Hourly

```python
df_upsampled = df.resample("H").ffill()

print(df_upsampled.head())
```

### **Output**

```text
                     sales
date                      
2025-01-01 00:00:00   100
2025-01-01 01:00:00   100
2025-01-01 02:00:00   100
2025-01-01 03:00:00   100
2025-01-01 04:00:00   100
```

### **Explanation**

* New rows created
* Missing values filled using forward fill

👉 Upsampling requires **data filling or interpolation** ([DataScienceBase][1])

---
hideInToc: true
---

# **Core Method: `resample()`**

## **Definition**

`resample()` groups time-series data into new intervals and applies aggregation.

## **Syntax**

```python
df.resample(rule).aggregation_function()
```

---
hideInToc: true
---

## **Common Frequency Rules**

| Rule  | Meaning   |
| ----- | --------- |
| `'D'` | Daily     |
| `'H'` | Hourly    |
| `'W'` | Weekly    |
| `'M'` | Monthly   |
| `'Q'` | Quarterly |
| `'Y'` | Yearly    |


---
hideInToc: true
---

### **Example**

```python
weekly = df.resample("W").mean()
print(weekly)
```

### **Explanation**

* Groups data weekly
* Calculates mean

👉 Works similar to `groupby()` but based on time

---
hideInToc: true
---

# **3. Time-Based Grouping**

### **Concept**

Time-based grouping organizes data into **groups based on specific time intervals** (e.g., days, weeks, months, years) to analyze each group separately.

* In Pandas, commonly done using:

  * **`groupby()`** with datetime components
  * **`resample()`** for time-indexed data

---
hideInToc: true
---

### **Example**

```python
df["month"] = df.index.month

grouped = df.groupby("month")["sales"].sum()

print(grouped)
```

### **Output**

```text
month
1    1000
Name: sales, dtype: int64
```

### **Explanation**

* Groups by month
* Aggregates sales


---
hideInToc: true
---

# **4. Rolling Window Operations**  

### **Definition**  
Rolling window operations compute metrics over a **moving (sliding) time window**, where a fixed-size subset of data shifts across the dataset.  

- Produces **a sequence of results**, each based on consecutive observations rather than the entire dataset  
- In Pandas, implemented using the **`rolling()`** method

---
hideInToc: true
---

## **Example: Moving Average**

```python
df["rolling_mean"] = df["sales"].rolling(window=3).mean()

print(df)
```

### **Output**

```text
            sales  rolling_mean
date                            
2025-01-01   100           NaN
2025-01-02   200           NaN
2025-01-03   150    150.0
2025-01-04   300    216.7
2025-01-05   250    233.3
```

### **Explanation**

* Window = 3 days
* Smooths fluctuations

👉 Useful for:

* Trend analysis
* Noise reduction

---
hideInToc: true
---

# **5. Time-Based Filtering**

### **Example**

```python
filtered = df["2025-01-02":"2025-01-04"]

print(filtered)
```

### **Output**

```text
            sales
date            
2025-01-02   200
2025-01-03   150
2025-01-04   300
```

### **Explanation**

* Slice by date range
* Works only with datetime index


---
hideInToc: true
---

# **6. Using `asfreq()` (Alternative to Resample)**

### **Definition**

* `asfreq()` **changes the frequency of a time-series dataset** without performing any aggregation or computation.

* Reindexes the data to a new time frequency, keeping existing values and introducing **`NaN`** for new time points.

* In Pandas, `asfreq()` is useful when you want to **align data to a specific frequency** without summarizing or modifying the original values.

---
hideInToc: true
---

### **Example**

```python
df_freq = df.asfreq("H")

print(df_freq.head())
```

### **Explanation**

* Inserts new timestamps
* Does not fill values

👉 Often combined with:

* `.ffill()`
* `.bfill()`


---
hideInToc: true
---

# **7. Real-World Example**

```python
import pandas as pd

dates = pd.date_range("2025-01-01", periods=10, freq="D")

df = pd.DataFrame({
    "date": dates,
    "sales": [100,120,130,140,150,160,170,180,190,200]
})

df.set_index("date", inplace=True)
# Monthly aggregation
monthly = df.resample("M").sum()
# Rolling average
df["rolling"] = df["sales"].rolling(3).mean()

print(monthly)
print(df.head())
```


---
hideInToc: true
---

# **Key Takeaways**

* Time series data is **time-indexed data**
* Resampling:

  * Changes frequency
  * Uses aggregation or filling
* Types:

  * Downsampling → aggregation
  * Upsampling → fill/interpolate
* Important tools:

  * `resample()`
  * `rolling()`
  * `asfreq()`
