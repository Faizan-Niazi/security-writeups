# 💀 security-writeups: built different fr fr

Welcome! This is a clean, aesthetic, dark-mode-friendly portfolio showcasing how I solve SQL injections and check if WAFs are sleeping. Honestly just out here studying, learning, and documenting the journey. No cap, just straight database-cooking.

---

## 🕶️ Who is FK-NIAZIII? (The Student Lore)

I'm **Muhammad Faizan Khan (FK-NIAZIII)**, currently a **4th-semester student at Air University Islamabad**. 

*   **Vibe:** Locked in and studying cybersecurity.
*   **Goal:** Understand backend security, learn how databases fold, and occasionally catch a WAF lacking.
*   **Mantra:** *Let us study and let the database cook.*

---

## 🛠️ The Cooking Lab (What's Inside)

### 💥 Damn Vulnerable Web App (DVWA)
Pure boolean-based blind exploitation where the server tried to stay silent but got extracted character-by-character anyway.
*   📁 [boolean-based-blind.md](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/DVWA/sql-injection/boolean-based-blind/boolean-based-blind.md) — *Extracting credentials with a custom Cluster Bomb attack in Burp Suite. The password hashes got caught lacking.*

### 🛡️ PortSwigger Academy SQL Injection Labs
Decimated these labs for study and practice.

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

### 🟩 HackTheBox (HTB)
Web challenges and boxes solved along the way.
*   📁 [guild.md](./HackTheBox/web/guild/guild.md) — *Chaining filtered SSTI (admin email leak), predictable unsalted SHA-256 reset tokens (account takeover), and unfiltered EXIF `Artist` tag SSTI for RCE.*

---

## 🌶️ Elite Shortcuts
*   Want to skip the talking and get straight to the cheat codes? Check out the [Elite SQLi Payload Cheat Sheet](file:///c:/Users/FAIZAN%20NIAZI/Desktop/Repositories/security-writeups/cheatsheets/payloads-cheat-sheet.md) to see how database tables fold.
