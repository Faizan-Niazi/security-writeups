Lab: SQL injection with filter bypass via XML encoding

**Description:**
This lab contains a SQL injection vulnerability in its stock check feature. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables.
The database contains a users table, which contains the usernames and passwords of registered users. To solve the lab, perform a SQL injection attack to retrieve the admin user's credentials, then log in to their account.

**Tools Used:**
- **BurpSuite** - For intercepting and analyzing HTTP requests/responses
- **Hack Vector Extension** - For encoding the SQL injection payload into HTML entities to bypass input filters

![Lab Problem](./images/01_lab_problem.jpg)

As the vulnerability was in the stock check feature, I clicked on "fetch stock," which generated a POST request submitting data in XML form.

![Intercepted POST Request 1](./images/01_intercepted_post_req.jpg)
![Intercepted POST Request 2](./images/02_intercepted_post_req.jpg)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<stockCheck>
    <productId>1</productId>
    <storeId>1</storeId>
</stockCheck>
```

Then I applied SQL injection in the storeId (because the vulnerability exists in it):

```xml
<storeId>1 select password from users</storeId>
```

I applied the ORDER BY method to see how many columns the original query returns. I checked ORDER BY 1 and 2.

It showed different output on 1 but the same on 2, which means it only returns 1 column at a time. I could have used UNION SELECT NULL, NULL or UNION SELECT NULL to see how many columns the injected query returns.

First, I tried a malicious injecting query without encoding. The server detected my query and sanitized it and showed the message "Attack Detected."

I put the query inside:

```xml
<storeId>1 select password from users</storeId>
```

![Query Without Encoding](./images/01_query_without_encoding.jpg)

Then I tried injecting the query after encoding it into HTML entities using the Hack Vector extension of BurpSuite.

I put the query inside:

```xml
<storeId>1 select password from users</storeId>
```

![Query With Encoding](./images/01_query_with_encoding.jpg)

First, I fetched all the usernames from the users table:

```xml
<storeId><@html_entities>
1 union select username from users
</@html_entities></storeId>
```

![Query With Encoding - Usernames](./images/02_query_with_encoding_usernames.jpg)

Second, I fetched all the passwords from the users table:

```xml
<storeId><@html_entities>
1 union select password from users
</@html_entities></storeId>
```

![Query With Encoding - Passwords](./images/03_query_with_encoding_passwords.jpg)

After determining this, I tried to list all the passwords and usernames to get the password and username of the administrator role.

After finding both, I tried to log in, and it logged in successfully.

![Lab Solved](./images/04_lab_solved.jpg)

Username: administrator
Password: 29a9z6w95kal677zznjy