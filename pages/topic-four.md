# **Common String Issues**

## **What are String Issues in Data?**

String issues refer to **inconsistencies, unwanted characters, or formatting problems** in text data that affect analysis.

## **Why String Cleaning is Important?**

* Ensures **data consistency**
* Prevents **incorrect grouping or matching**
* Improves **data quality and readability**

👉 Even small inconsistencies (like spaces or casing) can cause mismatches in joins and aggregations 

---
hideInToc: true
---
# **Major Types of String Issues**

## **1. Leading & Trailing Spaces**

### **Definition**

Extra spaces at the **beginning or end** of strings.

### **Problem**

* `"Alice"` ≠ `" Alice "`
* Causes mismatch in:

  * Joins
  * Grouping
  * Filtering

👉 Whitespace inconsistencies can break comparisons and analysis ([Vultr Docs][2])

---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

## **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": [" Alice", "Bob ", " Charlie "]
})

print(df)
```

### **Output**

```text
       Name
0     Alice
1      Bob 
2   Charlie 
```

:: right ::

## **Fix**

```python
df["Name_clean"] = df["Name"].str.strip()
print(df)
```

### **Output**

```text
       Name Name_clean
0     Alice      Alice
1      Bob        Bob
2   Charlie     Charlie
```

### **Explanation**

* `.str.strip()` removes:

  * spaces
  * tabs
  * newlines

👉 Standard method for whitespace cleaning

---
hideInToc: true
---

## **2. Case Inconsistency**

### **Definition**

Problems caused by **different capitalization** of the same text.

### **Problem**

* Variations like:

  * `"chennai"` vs `"Chennai"` vs `"CHENNAI"`
* Leads to:

  * Duplicate categories
  * Search mismatches
  * Data inconsistency

👉 Case differences are common when combining data from multiple sources

---
layout: two-cols
layoutClass: gap-10
hideInToc: true
---

## **Example**

```python
df = pd.DataFrame({
    "City": ["Chennai", "chennai", "CHENNAI"]
})

print(df)
```

### **Output**

```text
      City
0  Chennai
1  chennai
2  CHENNAI
```

:: right ::

## **Fix**

```python
df["City_clean"] = df["City"].str.lower()
print(df)
```

### **Output**

```text
      City City_clean
0  Chennai    chennai
1  chennai    chennai
2  CHENNAI    chennai
```

### **Other Options**

```python
df["City_clean"] = df["City"].str.upper()
```

```python
df["City_clean"] = df["City"].str.title()
```

---
hideInToc: true
---

## **3. Extra Spaces Within Text**

### **Definition**

Issues caused by **multiple or inconsistent spaces** inside strings.

### **Problem**

* Unexpected spaces:

  * `"New   York"` instead of `"New York"`
* Can lead to:

  * Search mismatches
  * Incorrect comparisons
  * Data inconsistencies


---
hideInToc: true
---

## **Example**

```python
df = pd.DataFrame({
    "City": ["New   York", "Los  Angeles"]
})
```

## **Fix (Using Regex)**

```python
df["City_clean"] = df["City"].str.replace(r"\s+", " ", regex=True)
print(df)
```

### **Output**

```text
           City    City_clean
0   New   York     New York
1  Los  Angeles  Los Angeles
```

### **Explanation**

* `\s+` → multiple spaces
* Replace with single space

---
hideInToc: true
---

## **4. Special Characters & Noise**

### **Definition**

Unwanted characters like:

* `@, #, $, %, !`
* Symbols in text

### **Problem**

* `"John@123"` → invalid name
* `"Price$100"` → noisy data

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "Name": ["John@123", "Alice#45"]
})
```

## **Fix**

```python
df["Name_clean"] = df["Name"].str.replace(r"[^a-zA-Z]", "", regex=True)
print(df)
```

### **Output**

```text
       Name Name_clean
0  John@123       John
1  Alice#45      Alice
```

### **Explanation**

* Removes non-alphabet characters
* Uses regex filtering

---
hideInToc: true
---

## **5. Encoding Issues**

### **Definition**

Problems due to **character encoding mismatches** (UTF-8, ASCII, etc.)

### **Problem**

* Strange symbols:

  * `"cafÃ©"` instead of `"café"`
* Hidden characters
* Data corruption

👉 Encoding inconsistencies are common when data comes from multiple sources ([Wisdoms][3])

---
hideInToc: true
---

### **Example**

```python
df = pd.read_csv("file.csv", encoding="utf-8")
```

### **Fix Options**

* Use correct encoding:

```python
encoding="utf-8"
encoding="latin1"
```

* Clean text:

```python
df["text"] = df["text"].str.encode("utf-8", "ignore").str.decode("utf-8")
```

---
hideInToc: true
---

## **6. Typos & Inconsistent Labels**

### **Definition**

Errors caused by **spelling mistakes, inconsistent naming conventions, or variations in labels** across datasets.

### **Problem**

* Inconsistent labels:

  * `"Customer ID"` vs `"Cust ID"` vs `"customer_id"`
* Spelling mistakes:

  * `"Recieved"` instead of `"Received"`
* Mixed casing or formatting:

  * `"USA"` vs `"Usa"` vs `"usa"`
---
hideInToc: true
---

## **Example**

```python
df = pd.DataFrame({
    "City": ["Chennai", "Chennay", "Chenai"]
})
```

## **Fix**

```python
df["City_clean"] = df["City"].replace({
    "Chennay": "Chennai",
    "Chenai": "Chennai"
})
```

### **Output**

```text
       City City_clean
0   Chennai    Chennai
1  Chennay    Chennai
2   Chenai    Chennai
```

---
hideInToc: true
---

## **7. Mixed Data Types (String vs Numeric)**

### **Definition**

Issues caused by **inconsistent data types** in a single column, often numbers being stored as strings or text fields containing numeric values.

### **Problem**

* Arithmetic operations fail:

  * `"100"` (string) + `50` (numeric) → error or unintended concatenation `"10050"`
* Sorting problems:

  * `"2"`, `"10"`, `"1"` (as strings) sorts as `"1"`, `"10"`, `"2"` instead of numeric order

👉 Mixed types are common when **data comes from CSVs, Excel sheets, or user inputs**, and can silently corrupt analysis

---
hideInToc: true
---

## **Example**

```python
df = pd.DataFrame({
    "Price": ["100", "200", "300"]
})
```

## **Fix**

```python
df["Price"] = df["Price"].astype(int)
```

**Output:**

```
   Price
0    100
1    200
2    300
```


---
hideInToc: true
---

# **Real-World Example (Combined Cleaning)**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["  ALICE  ", "bob@", "CharLie  "],
    "City": ["Chennai", "chennai ", "CHENNAI"]
})
# Cleaning
df["Name"] = df["Name"].str.strip().str.title().str.replace(r"[^a-zA-Z]", "", regex=True)
df["City"] = df["City"].str.strip().str.lower()

print(df)
```

### **Output**

```text
     Name     City
0   Alice  chennai
1     Bob  chennai
2 Charlie  chennai
```

---
hideInToc: true
---

# **Key Takeaways**

* Common string issues include:

  * Spaces
  * Case inconsistency
  * Special characters
  * Encoding issues
* Use:

  * `.str.strip()`
  * `.str.lower() / upper()`
  * `.str.replace()`
* Always:
  👉 **Standardize text before analysis**



---
hideInToc: true
---

# **4.2 String Operations in pandas**

## **What are String Operations in pandas?**

String operations in pandas allow you to **clean, transform, analyze, and manipulate text data efficiently** using built-in vectorized functions.


---
hideInToc: true
---

## **Core Concept: `.str` Accessor**

👉 In pandas, all string operations are performed using the **`.str` accessor**

* Applies operations **element-wise** on a column
* Works only on **string (object) type columns**
* Avoids loops → faster and efficient

📌 Example:

```python
df["column"].str.method()
```

👉 `.str` enables vectorized string processing across a Series without explicit loops ([FreeAcademy.ai][1])


---
hideInToc: true
---

# **Categories of String Operations**

# **1. Case Conversion Operations**

## **Methods**

* `.str.lower()` → convert to lowercase
* `.str.upper()` → convert to uppercase
* `.str.title()` → capitalize each word



---
layout: two-cols
layoutClass: gap-5
hideInToc: true
---

## **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["ALICE", "bob", "ChArLiE"]
})

df["lower"] = df["Name"].str.lower()
df["upper"] = df["Name"].str.upper()
df["title"] = df["Name"].str.title()

print(df)
```

:: right ::

### **Output**

```text
      Name   lower   upper    title
0    ALICE   alice   ALICE    Alice
1      bob     bob     BOB      Bob
2  ChArLiE  charlie  CHARLIE  Charlie
```

## **Use Case**

* Standardizing text before:

  * grouping
  * joining datasets


---
hideInToc: true
---

# **2. Whitespace Handling**

## **Methods**

* `.str.strip()` → remove both sides
* `.str.lstrip()` → left side
* `.str.rstrip()` → right side


---
hideInToc: true
---

## **Example**

```python
df = pd.DataFrame({
    "Name": ["  Alice", "Bob  ", "  Charlie  "]
})

df["clean"] = df["Name"].str.strip()
print(df)
```

### **Output**

```text
          Name    clean
0        Alice    Alice
1        Bob        Bob
2    Charlie    Charlie
```

### **Insight**

👉 Removes unwanted whitespace → improves matching accuracy 


---
hideInToc: true
---

# **3. String Replacement**

## **Method**

* `.str.replace()`

### **Example**

```python
df = pd.DataFrame({
    "Text": ["Price$100", "Price$200"]
})

df["clean"] = df["Text"].str.replace("$", "", regex=False)
print(df)
```

### **Output**

```text
        Text   clean
0  Price$100  Price100
1  Price$200  Price200
```


### **Insight**

* Works like Python `replace()` but applies to entire column

---
hideInToc: true
---

# **4. Searching & Filtering Strings**

## **Methods**

* `.str.contains()` → check substring
* `.str.startswith()`
* `.str.endswith()`


---
hideInToc: true
---

## **Example**

```python
df = pd.DataFrame({
    "City": ["Chennai", "Salem", "Coimbatore"]
})

filtered = df[df["City"].str.contains("ai")]
print(filtered)
```

### **Output**

```text
      City
0  Chennai
```

### **More Examples**

```python
df[df["City"].str.startswith("C")]
df[df["City"].str.endswith("e")]
```

### **Insight**

👉 Similar to SQL `LIKE` queries ([datascienceclubuvu.github.io][2])


---
hideInToc: true
---


# **5. String Length & Validation**

## **Methods**

* `.str.len()` → length
* `.str.isdigit()` → numeric check
* `.str.isalpha()` → alphabet check


---
hideInToc: true
---


## **Example**

```python
df = pd.DataFrame({
    "Code": ["A123", "456", "XYZ"]
})

df["length"] = df["Code"].str.len()
df["is_digit"] = df["Code"].str.isdigit()

print(df)
```

### **Output**

```text
   Code  length  is_digit
0  A123       4     False
1   456       3      True
2   XYZ       3     False
```

## **Use Case**

* Data validation
* Detect incorrect entries


---
hideInToc: true
---

# **6. Splitting Strings**

## **Method**

* `.str.split()`

### **Example**

```python
df = pd.DataFrame({
    "FullName": ["Alice Smith", "Bob John"]
})

df[["First", "Last"]] = df["FullName"].str.split(" ", expand=True)
print(df)
```

### **Output**

```text
      FullName  First   Last
0  Alice Smith  Alice  Smith
1    Bob John    Bob   John
```

### **Insight**

👉 Can create **multiple columns from one column**

---
hideInToc: true
---


# **7. Extracting Patterns (Regex)**

## **Method**

* `.str.extract()`

### **Example**

```python
df = pd.DataFrame({
    "Email": ["user1@gmail.com", "user2@yahoo.com"]
})

df["Domain"] = df["Email"].str.extract(r"@(.+)")
print(df)
```

### **Output**

```text
              Email      Domain
0  user1@gmail.com   gmail.com
1  user2@yahoo.com   yahoo.com
```

### **Insight**

👉 Extracts specific patterns using regex

---
hideInToc: true
---

# **8. Combining Strings**

## **Method**

* `.str.cat()`

### **Example**

```python
df = pd.DataFrame({
    "First": ["Alice", "Bob"],
    "Last": ["Smith", "John"]
})

df["Full"] = df["First"].str.cat(df["Last"], sep=" ")
print(df)
```

### **Output**

```text
   First   Last        Full
0  Alice  Smith  Alice Smith
1    Bob   John    Bob John
```

---
hideInToc: true
---

# **9. Chaining String Operations (Best Practice)**

## **Concept**

* Apply multiple string operations **in a single line** for cleaner and more readable code.

<div class="grid grid-cols-2 gap-5 my-2">
<div>

## **Example**

```python id="k3x0bq"
import pandas as pd

df = pd.DataFrame({
    "Name": ["  ALICE@", "bob ", "ChArLie#"]
})

df["clean"] = (
    df["Name"]
    .str.strip()                       # remove leading/trailing spaces
    .str.lower()                       # convert to lowercase
    .str.replace(r"[^a-z]", "", regex=True)  # remove non-alphabetic characters
)

print(df)
```

</div>
<div>

### **Output**

```text id="z8pw7c"
        Name    clean
0    ALICE@    alice
1       bob       bob
2  ChArLie#  charlie
```

</div>
</div>

---
hideInToc: true
---

# **Advantages of pandas String Operations**

* Vectorized → fast execution
* Clean and readable code
* Handles missing values automatically
* Powerful regex support


---
hideInToc: true
---

# **Common Mistakes**

## ❌ Applying `.str` on non-string columns

```python
df["col"].str.lower()  # Error if not string
```

✔ Fix:

```python
df["col"] = df["col"].astype(str)
```

## ❌ Ignoring missing values

✔ Fix:

```python
df["col"].fillna("").str.lower()
```


---
hideInToc: true
---

# **Key Takeaways**

* Use `.str` accessor for all string operations
* Categories:

  * Transformation
  * Cleaning
  * Searching
  * Splitting
  * Extraction
* Supports:

  * Regex
  * Method chaining
* Essential for **real-world data cleaning**


---
hideInToc: true
---


# **Introduction to Regular Expressions (Regex)**

Regular Expressions (Regex) are **patterns used to match, search, extract, or manipulate text data** based on specific rules.

## **What is Regular Expression (Regex)?**

A Regular Expression is a sequence of characters that defines a **search pattern**, mainly used for:

* Pattern matching
* Data validation
* Text extraction
* Data cleaning

👉 Regex is widely used in data preprocessing to handle **complex string patterns efficiently**


---
hideInToc: true
---



## **Why Regex is Important in Data Cleaning**

* Handles **unstructured text data**
* Identifies patterns like:

  * Emails
  * Phone numbers
  * Dates
* Enables **powerful search and replace operations**

👉 Without regex, handling complex string transformations becomes inefficient and error-prone


---
hideInToc: true
---


# **How Regex Works (Conceptual Understanding)**

Regex operates by:

1. Defining a **pattern**
2. Applying it to text
3. Matching parts that satisfy the pattern


---
hideInToc: true
---



## **Example**

```python
import re

text = "My number is 9876543210"

pattern = r"\d+"

result = re.findall(pattern, text)

print(result)
```

### **Output**

```text
['9876543210']
```

## **Explanation**

* `\d+` → matches one or more digits
* Regex scans text → extracts matching pattern


---
hideInToc: true
---

# **Basic Regex Syntax**

## **1. Literal Characters**

### **Definition**

Literal characters match **exact text values**


### **Example**

```python
import re
text = "hello world"

print(re.findall("hello", text))
```

### **Output**

```text
['hello']
```

### **Explanation**

* Matches exact word `"hello"`
* Case-sensitive by default

---
hideInToc: true
---



# **2. Character Classes**

## **Definition**

Character classes match **a set of characters instead of exact text**

## **Common Character Classes**

| Pattern | Meaning                           |
| ------- | --------------------------------- |
| `\d`    | Digit (0–9)                       |
| `\D`    | Non-digit                         |
| `\w`    | Word character (a-z, A-Z, 0-9, _) |
| `\W`    | Non-word character                |
| `\s`    | Whitespace                        |


---
hideInToc: true
---

## **Example**

```python
import re
text = "Order123"

print(re.findall(r"\d", text))
```

### **Output**

```text
['1', '2', '3']
```

## **Explanation**

* `\d` extracts all digits

---
hideInToc: true
---

# **3. Quantifiers**

## **Definition**

Quantifiers define **how many times a pattern should repeat**

### **Common Quantifiers**

| Symbol  | Meaning               |
| ------- | --------------------- |
| `+`     | One or more           |
| `*`     | Zero or more          |
| `?`     | Zero or one           |
| `{n}`   | Exactly n times       |
| `{n,m}` | Between n and m times |

---
hideInToc: true
---



## **Example**

```python
import re

text = "aaa ab aaaa"

print(re.findall(r"a+", text))
```

### **Output**

```text
['aaa', 'a', 'aaaa']
```

## **Explanation**

* `a+` → matches continuous sequence of "a"


---
hideInToc: true
---

# **4. Anchors**

## **Definition**

Anchors define **position of pattern in text**

### **Types**

| Symbol | Meaning         |
| ------ | --------------- |
| `^`    | Start of string |
| `$`    | End of string   |

---
hideInToc: true
---



## **Example**

```python
import re

text = "Python is great"

print(re.findall(r"^Python", text))
```

### **Output**

```text
['Python']
```

## **Explanation**

* Matches only if "Python" is at the beginning


---
hideInToc: true
---



# **5. Wildcard (Dot Operator)**

## **Definition**

`.` matches **any single character except newline**


## **Example**

```python
import re

text = "cat bat rat"

print(re.findall(r".at", text))
```

### **Output**

```text
['cat', 'bat', 'rat']
```

## **Explanation**

* `.at` → matches any character followed by "at"


---
hideInToc: true
---



# **6. Character Sets (Custom Matching)**

## **Definition**

Square brackets `[ ]` define **custom set of characters**


## **Example**

```python
import re

text = "cat bat mat"

print(re.findall(r"[cb]at", text))
```

### **Output**

```text
['cat', 'bat']
```

## **Explanation**

* Matches words starting with `c` or `b`


---
hideInToc: true
---



# **7. Negation in Character Sets**

## **Definition**

`[^ ]` matches characters **not in the set**



### **Example**

```python
import re

text = "cat bat rat"

print(re.findall(r"[^c]at", text))
```

#### **Output**

```text
['bat', 'rat']
```

### **Explanation**

* Excludes "c" → matches others


---
hideInToc: true
---



# **8. Grouping & Parentheses**

## **Definition**

Parentheses `( )` group patterns together and capture matches


## **Example**

```python
import re

text = "abc123 xyz456"

print(re.findall(r"(\w+)(\d+)", text))
```

### **Output**

```text
[('abc', '123'), ('xyz', '456')]
```

## **Explanation**

* Splits letters and numbers into groups


---
hideInToc: true
---



# **9. Alternation (OR Operator)**

## **Definition**

`|` works as OR condition

## **Example**

```python
import re

text = "cat dog bird"

print(re.findall(r"cat|dog", text))
```

### **Output**

```text
['cat', 'dog']
```

## **Explanation**

* Matches either "cat" or "dog"


---
hideInToc: true
---



# **10. Escape Characters**

## **Definition**

`\` is used to treat special characters as literals


## **Example**

```python
import re

text = "price is $100"

print(re.findall(r"\$", text))
```

### **Output**

```text
['$']
```

## **Explanation**

* `$` normally means end → escaped to match literal


---
hideInToc: true
---



# **Regex Functions in Python (`re` module)**

## **1. `re.findall()`**

### **Definition**

Returns all matches as a list

```python
re.findall(pattern, text)
```

## **Example**

```python
import re

text = "abc123 xyz456"

print(re.findall(r"\d+", text))
```

### **Output**

```text
['123', '456']
```


---
hideInToc: true
---



## **2. `re.search()`**

### **Definition**

Returns first match (if exists)


```python
re.search(pattern, text)
```

## **Example**

```python
match = re.search(r"\d+", "abc123")

print(match.group())
```

### **Output**

```text
123
```


---
hideInToc: true
---



## **3. `re.sub()`**

### **Definition**

Replaces matched patterns

```python
re.sub(pattern, replacement, text)
```

## **Example**

```python
import re

text = "Price is 100"

print(re.sub(r"\d+", "XXX", text))
```

### **Output**

```text
Price is XXX
```


---
hideInToc: true
---



## **4. `re.match()`**

### **Definition**

Matches only at the beginning

```python
re.match(pattern, text)
```

## **Example**

```python
import re
text = "Hello123"
# Check if the string starts with letters
result = re.match(r"[A-Za-z]+", text)
if result:
    print("Matched:", result.group())
else:
    print("No match")
```

## **Output**

```text
Matched: Hello
```

---
hideInToc: true
---



# **Using Regex in pandas**


## **Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Email": ["user1@gmail.com", "user2@yahoo.com"]
})

df["domain"] = df["Email"].str.extract(r"@(.+)")
print(df)
```

### **Output**

```text
              Email       domain
0  user1@gmail.com   gmail.com
1  user2@yahoo.com   yahoo.com
```


---
hideInToc: true
---



# **Key Takeaways**

* Regex is a **powerful pattern matching tool**
* Core components:
  * Character classes
  * Quantifiers
  * Anchors
  * Groups
* Python `re` module provides:
  * findall
  * search
  * sub
* Widely used for:
  * Data cleaning
  * Validation
  * Extraction

---
hideInToc: true
---

# **4.4 Regex in Data Cleaning**

## **What is Regex in Data Cleaning?**

Regex (regular expressions) allows **pattern-based operations** to:

* Extract meaningful information
* Replace inconsistent values
* Validate formats
* Standardize messy text

### **Definition**

* Regex enables **rule-driven text transformations**, letting you clean large datasets efficiently without manual editing.
* Instead of checking each row individually, regex performs **automated pattern matching across entire columns**.

---
hideInToc: true
---



# **Why Regex is Powerful in Data Cleaning**

* Works on **unstructured text**
* Handles **multiple formats simultaneously**
* Scales to **large datasets efficiently**
* Eliminates manual cleaning effort

👉 For example, phone numbers written in different formats can be standardized using a single regex rule 


---
hideInToc: true
---

# **Core Regex Applications in Data Cleaning**
## **1. Pattern-Based Replacement**

### **Concept**

Replace unwanted patterns with clean values using regex.

### **Method**

```python
Series.str.replace(pattern, replacement, regex=True)
```

👉 The `regex=True` parameter enables pattern-based matching instead of literal replacement 


---
hideInToc: true
---

### **Example: Cleaning Names**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Alice Smith", "Charile123", "Bob  Jones"]
})

df["Name_clean"] = df["Name"].str.replace(r"Charile\d*", "Charlie", regex=True)

print(df)
```

#### **Output**

```text
           Name   Name_clean
0  Alice Smith  Alice Smith
1   Charile123      Charlie
2   Bob  Jones   Bob  Jones
```

---
hideInToc: true
---

## **2. Removing Unwanted Characters**

### **Concept**

Remove noise such as:
* Symbols
* Special characters
* Extra punctuation


---
hideInToc: true
---



### **Example: Clean Phone Numbers**

```python
df = pd.DataFrame({
    "Phone": ["123-456-7890", "(987)654-3210", "555 123 4567"]
})

df["Phone_clean"] = df["Phone"].str.replace(r"[^\d]", "", regex=True)

print(df)
```

#### **Output**

```text
            Phone Phone_clean
0    123-456-7890   1234567890
1  (987)654-3210   9876543210
2   555 123 4567   5551234567
```

### **Explanation**

* `[^\d]` → remove everything except digits
* Standardizes all formats

👉 Common real-world use case ([SparkCodehub][2])


---
hideInToc: true
---



## **3. Extracting Specific Patterns**

### **Concept**

Extract useful information from text into new columns.

### **Method**

```python
Series.str.extract(pattern)
```


---
hideInToc: true
---



### **Example: Extract Email Domain**

```python
df = pd.DataFrame({
    "Email": ["user1@gmail.com", "user2@yahoo.com"]
})

df["Domain"] = df["Email"].str.extract(r"@(.+)")
print(df)
```

#### **Output**

```text
              Email      Domain
0  user1@gmail.com   gmail.com
1  user2@yahoo.com   yahoo.com
```

### **Explanation**

* `@(.+)` → extract everything after `@`
* Creates structured column

👉 Helps convert **raw text → structured data**


---
hideInToc: true
---



## **4. Validating Data Using Regex**

### **Concept**

Check whether data follows a valid format.

### **Method**

```python
Series.str.contains(pattern)
```

👉 Returns True/False for each row ([programiz.com][4])


---
hideInToc: true
---

### **Example: Validate Email Format**

```python
df = pd.DataFrame({
    "Email": ["user@gmail.com", "invalid_email", "test@yahoo.com"]
})
df["Valid"] = df["Email"].str.contains(r"@[\w.-]+\.\w+$", regex=True)

print(df)
```

#### **Output**

```text
              Email  Valid
0   user@gmail.com   True
1    invalid_email  False
2  test@yahoo.com   True
```

### **Explanation**

* Pattern ensures:

  * `@` present
  * domain exists
  * proper extension

---
hideInToc: true
---



## **5. Splitting Text Using Regex**

### **Concept**

Split strings using multiple delimiters.


---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "Text": ["Name:John", "City-Chennai", "Age 25"]
})
df["Split"] = df["Text"].str.split(r"[:\-\s]", regex=True)

print(df)
```


#### **Output**

```text
           Text         Split
0     Name:John   [Name, John]
1  City-Chennai [City, Chennai]
2        Age 25      [Age, 25]
```

### **Explanation**

* `[:\-\s]` → split on:

  * colon `:`
  * hyphen `-`
  * space

---
hideInToc: true
---

## **6. Standardizing Data Formats**

### **Concept**

Convert inconsistent formats into a standard structure.


---
hideInToc: true
---

### **Example: Format Phone Numbers**

```python
df = pd.DataFrame({
    "Phone": ["1234567890", "9876543210"]
})
df["Formatted"] = df["Phone"].str.replace(
    r"(\d{3})(\d{3})(\d{4})",
    r"\1-\2-\3",
    regex=True
)

print(df)
```

#### **Output**

```text
        Phone     Formatted
0  1234567890  123-456-7890
1  9876543210  987-654-3210
```

### **Explanation**

* `(\d{3})(\d{3})(\d{4})` → groups digits
* `\1-\2-\3` → formats them

---
hideInToc: true
---



## **7. Case-Insensitive Cleaning**

### **Concept**

Match patterns regardless of case.

---
hideInToc: true
---

### **Example**

```python
df = pd.DataFrame({
    "Status": ["Active", "inactive", "ACTVE"]
})
df["Clean"] = df["Status"].str.replace(r"(?i)active", "Active", regex=True)

print(df)
```

#### **Output**

```text
     Status   Clean
0    Active  Active
1  inactive  Active
2     ACTVE   ACTVE
```

### **Explanation**

* `(?i)` → case-insensitive flag
* Matches all variations

👉 Useful for **category standardization** ([SparkCodehub][2])

---
hideInToc: true
---

## **Real-World Combined Example**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["John123", "Alice@", "Bob!!"],
    "Phone": ["123-456-7890", "(987)654-3210", "555 123 4567"]
})
# Clean names
df["Name"] = df["Name"].str.replace(r"[^a-zA-Z]", "", regex=True)
# Clean phone numbers
df["Phone"] = df["Phone"].str.replace(r"[^\d]", "", regex=True)

print(df)
```

#### **Output**

```text
    Name       Phone
0   John  1234567890
1  Alice  9876543210
2    Bob  5551234567
```

---
hideInToc: true
---



## **Best Practices for Regex in Data Cleaning**

### **1. Always Test Patterns**

* Use small sample data before applying to full dataset

### **2. Use Raw Strings (`r""`)**

* Avoid escape issues

### **3. Handle Missing Values**

```python
df["col"].fillna("").str.replace(...)
```

### **4. Avoid Over-Complex Patterns**

* Keep regex readable and maintainable

### **5. Use Vectorized Operations**

* Avoid loops → use `.str` methods
  👉 Vectorized regex is significantly faster for large datasets ([pythontutorials.net][5])


---
hideInToc: true
---



# **Key Takeaways**

* Regex enables:

  * Replacement
  * Extraction
  * Validation
  * Standardization
* Core pandas methods:

  * `.str.replace()`
  * `.str.extract()`
  * `.str.contains()`
  * `.str.split()`
* Essential for:
  👉 Real-world messy text data
