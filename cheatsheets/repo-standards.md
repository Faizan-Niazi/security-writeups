# 🕶️ FK-NIAZIII Repository Standards & AI Prompt Context

Copy-paste this entire file into any new AI assistant chat session to instantly load the exact identity, style, and file organization rules for this repository.

---

## 👤 1. User Identity & Context
*   **Name:** Muhammad Faizan Khan (FK-NIAZIII)
*   **Academic Status:** 4th-semester student
*   **Institution:** Air University Islamabad
*   **Vibe:** Humble, chill GenZ hacker. Locked in, out here to study, learn backend security, and document the journey.

---

## ✍️ 2. Writeup Writing Style (Offensive Pentester Logs)
*   **Perspective:** Always write in the **first-person active voice** (e.g., *"I intercepted the request..."*, *"I injected the payload..."*).
*   **Format:** Focus strictly on **real exploitation steps**, **executable code blocks**, and **inline screenshot proof**.
*   **BOILERPLATE BAN:** Under no circumstances should you add dry, corporate, academic templates like:
    *   ❌ *Executive Summary / Severity Ratings*
    *   ❌ *CVSS Scores / Impact Ratings*
    *   ❌ *Academic Remediation Checklists / Lessons Learned*
*   **Document Headers:** Every single writeup must start with:
    ```markdown
    Lab: [Lab Name]

    **Description:**
    [Brief 1-2 sentence description of the lab and target goal]

    **Tools Used:**
    - **BurpSuite** - [Brief tool purpose]
    - [Other tools used]
    ```

---

## 📁 3. Naming & Folder Organization Rules
To prevent broken paths and keep the repository perfectly clean:
*   **Case & Characters:** All folder and image names must be **lowercase kebab-case** (no spaces, no underscores, no camelCase).
    *   *Correct:* `bypass-via-xml-encoding`, `recovered-pass-username-burpsuite.jpg`
    *   *Incorrect:* `bypass via XML encoding`, `recoveredPassUsernameBurpsuite.JPG`
*   **Screenshot Storage:** Every lab folder must contain an `images/` subfolder containing the exact screenshot files.
*   **DVWA Sibling Structure:** For DVWA labs that have multiple security levels, create separate sibling files inside the vulnerability folder:
    *   `boolean-blind-low.md` (or the base file specifying Security Level: Low)
    *   `boolean-blind-medium.md`
    *   `boolean-blind-high.md`

---

## 🏗️ 4. Active Repository Structure Reference
```text
security-writeups/
├── README.md                           <-- (Main GenZ Portfolio Hub)
├── cheatsheets/
│   ├── payloads-cheat-sheet.md         <-- (All active lab & generic SQLi templates)
│   └── repo-standards.md               <-- (This instructions file)
├── DVWA/
│   └── sql-injection/
│       └── boolean-based-blind/
│           ├── boolean-based-blind.md  <-- (Low security writeup)
│           ├── boolean-blind-medium.md <-- (Future medium writeup)
│           ├── boolean-blind-high.md   <-- (Future high writeup)
│           └── images/
└── PortSwigger/
    └── sql-injection/
        ├── blind-sql-attacks/
        ├── union-attacks/
        └── bypass-via-xml-encoding/
```
