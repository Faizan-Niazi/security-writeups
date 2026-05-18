Lab: SQL Injection UNION Attack: Finding a Column Containing Text

**Description:**
This lab contains a SQL injection vulnerability in the product category filter. The results from the database query are reflected directly in the application's response, allowing us to use a UNION-based attack to retrieve data from other tables. To solve the lab, identify which columns are compatible with string data, then return an additional row containing the specific target value.

**Tools Used:**
- **BurpSuite** - For intercepting, analyzing HTTP requests, and executing query payloads.

---

### Step 1: Determine the Number of Columns

First, I needed to identify how many columns the original backend query returns. I used the `ORDER BY` technique on the product category parameter to probe different column indexes until the query failed.

* **Payload:**
  ```sql
  ' ORDER BY 3--
  ```

* **Execution:** I incremented the index and tested up to 3. The page loaded successfully with 3, but failed on 4. This confirmed that the original query returns exactly **3 columns**.

![Order by 3 test](images/01-finding-a-column.jpg)

---

### Step 2: Identify Columns Compatible with String Data

Next, I needed to identify which of the 3 columns is capable of accepting string data. I constructed a `UNION SELECT` payload containing the target random string value (`KMoZ9r`) and `null` values.

* **Initial Test Payload (All Nulls):**
  ```sql
  ' UNION SELECT null,null,null--
  ```

* **Refined Payload (Testing Column 2):**
  ```sql
  ' UNION SELECT null,'KMoZ9r',null--
  ```

  **Result:** The query completed successfully and rendered the string `KMoZ9r` directly onto the product page, confirming **Column 2 is compatible with string data**, solving the lab!

![UNION SELECT Result](images/02-finding-a-column.jpg)
