Lab: SQL Injection UNION Attack: Retrieving Multiple Values in a Single Column

**Description:**
This lab contains a SQL injection vulnerability in the product category filter. The query results are reflected in the application's response, allowing an attacker to use a UNION-based attack to extract data from other tables. To solve the lab, perform a SQL injection UNION attack to retrieve all usernames and passwords from the `users` table, then use the extracted credentials to log in as the administrator.

**Tools Used:**
- **BurpSuite** - For intercepting, analyzing HTTP requests, and executing query payloads.

---

### Step 1: Determine the Number of Columns

First, I identified how many columns are returned by the original query using the `ORDER BY` technique.

* **Payload:**
  ```sql
  ' ORDER BY 2--
  ```

* **Execution:** Testing incrementally confirmed that `ORDER BY 2` succeeds, but `ORDER BY 3` fails, indicating that the original backend query returns exactly **2 columns**.

![Order BY 2 Test](images/01-multiple-values-single-column.jpg)

---

### Step 2: Retrieve Multiple Values in a Single Column

Since the query returns only 2 columns but we need to extract both usernames and passwords, I used **string concatenation** (`||` operator for PostgreSQL) to combine both values into a single column.

* **Concatenation Payload:**
  ```sql
  ' UNION SELECT null,username || ' ' || password FROM users--
  ```

  **Result:** The query completed successfully, rendering all user credentials directly onto the product page in the format: `username password`.

![UNION SELECT with Concatenation](images/02-multiple-values-single-column.jpg)

---

### Step 3: Extract Credentials and Authenticate

From the results of the UNION query, I extracted the administrator's credentials:

* **Recovered Credentials:**
  * **Username:** administrator
  * **Password:** gx3cmm450p8liacjo480

I logged in using these recovered credentials:

**Result:** Successfully authenticated as the administrator, solving the lab!

![Lab Solved - Administrator Login](images/03-multiple-values-single-column.jpg)
