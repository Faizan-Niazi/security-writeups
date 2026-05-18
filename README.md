# 💀 security-writeups: built different fr fr

A sleek, aesthetic, dark-mode-friendly portfolio showcasing how I cook databases, decimate WAFs, and leak sensitive credentials. No cap, just straight shell-dropping and data-exfiltrating rizz. 

---

## 🕶️ Who is Faizan? (The Lore)

I'm Faizan, a security researcher and pentester who is simply **built different**. While others are out there asking "is it safe?", I'm out here sending payloads that make the database fold instantly. 

*   **Vibe:** Locked in 24/7.
*   **Hobby:** Cooking WAFs for breakfast.
*   **Mantra:** *"Let him cook."*

---

## 🛠️ The Cooking Lab (What's Inside)

### 💥 Damn Vulnerable Web App (DVWA)
Where it all started. Pure boolean-based blind exploitation where the server tried to stay silent but got extracted character-by-character anyway.
*   📁 [boolean-based-blind.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/DVWA/sql-injection/boolean-based-blind/boolean-based-blind.md) — *Extracting credentials with a custom Cluster Bomb attack in Burp Suite. The password hashes got caught lacking.*

### 🛡️ PortSwigger Academy SQL Injection Labs
The holy grail of SQLi labs. Absolutely decimated them.

#### 1. Blind SQL Attacks (The Inferential Rizz)
*   📁 [conditional-responses.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/blind-sql-attacks/01-conditional-responses/conditional-responses.md) — *Making the DB say "Welcome back" to leak the admin password. Very demure, very mindful.*
*   📁 [conditional-errors.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/blind-sql-attacks/02-conditional-errors/conditional-errors.md) — *Forcing Oracle to trigger divide-by-zero database errors to leak the flag. Database got cooked fr fr.*
*   📁 [out-of-band-exfiltration.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/blind-sql-attacks/03-out-of-band-exfiltration/out-of-band-exfiltration.md) — *XML External Entity (XXE) injection that forces the DB to exfiltrate passwords directly to my Burp Collaborator host. Pure wizardry.*

#### 2. Union Attacks (The Data Dump)
*   📁 [finding-column-containing-text.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/union-attacks/01-finding-column-containing-text/finding-column-containing-text.md) — *Probing column counts with ORDER BY and finding where text fits. Standard warm-up.*
*   📁 [retrieving-multiple-values-in-single-column.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/union-attacks/02-retrieving-multiple-values-in-single-column/retrieving-multiple-values-in-single-column.md) — *Concatenating usernames and passwords with standard delimiters when the columns are tight.*
*   📁 [listing-database-contents-non-oracle.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/union-attacks/03-listing-database-contents-non-oracle/listing-database-contents-non-oracle.md) — *Querying information_schema to map the tables, columns, and credentials. Full DB takeover.*
*   📁 [listing-database-contents-oracle.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/union-attacks/04-listing-database-contents-oracle/listing-database-contents-oracle.md) — *Oracle-specific data-dictionary mapping utilizing the mandatory FROM dual syntax. Oracle didn't stand a chance.*

#### 3. Bypass Attacks
*   📁 [bypass-via-xml-encoding.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/PortSwigger/sql-injection/bypass-via-xml-encoding/bypass-via-xml-encoding.md) — *Obfuscating SQL payloads into HTML entities inside XML parameters to bypass signature-based WAFs. The WAF was literally sleeping on the job.*

---

## 🌶️ Elite Shortcuts
*   Want to skip the talking and get straight to the cheat codes? Check out the [Elite SQLi Payload Cheat Sheet](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/cheatsheets/payloads-cheat-sheet.md) to make database admins cry.
