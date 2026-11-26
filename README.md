# 🛡️ Mediroza General Hospital — Black-Box Web Application Penetration Test

> **⚠️ Legal & Authorization Disclaimer:**  
> This security assessment was conducted strictly within an authorized, controlled educational environment as part of the **NetworkWalks Training Academy (Week 4 Capstone Project)** with explicit written permission. All techniques and findings documented here are for educational and defensive security purposes only.

---

## 📌 Project Overview

This repository documents an end-to-end **Black-Box Penetration Testing & Vulnerability Assessment** conducted against **Mediroza General Hospital** (`https://medirozahospital.com`). Operating from the perspective of an external threat actor with zero prior credentials or source code access, the engagement demonstrates how chaining web misconfigurations and application-level vulnerabilities can lead to complete authentication bypass, cryptographic compromise, and full database exposure.

* **Target Scope:** `https://medirozahospital.com`
* **Assessment Type:** Black-Box Web Application Penetration Test
* **Methodology:** OWASP Web Security Testing Guide (WSTG) & CVSS v3.1 Risk Scoring
* **Assessor:** Sanyam Maurya

---

## 🛠️ Tools & Technologies Used

| Category | Tools / Utilities |
| :--- | :--- |
| **Passive & Active Recon** | `whois`, `dig`, `wafw00f`, `nmap`, `curl` |
| **Web Exploitation** | Manual SQL Injection Payloads, Browser DevTools |
| **Cryptographic Analysis** | `ExifTool`, OnlineHashCrack PDF Extractor, NetworkWalks Password Cracker (`rockyou.txt`) |
| **Reporting & Documentation** | CVSS v3.1 Calculator, Microsoft Word / PDF Reporting |

---

## 🚀 Engagement Milestones & Attack Chain

### 🔹 Milestone 1: Reconnaissance & SQL Injection Authentication Bypass
* **Reconnaissance:** DNS and WHOIS enumeration identified the hosting infrastructure (`199.188.201.16`), while `wafw00f` detected a **LiteSpeed WAF**.
* **Path Disclosure & Directory Listing:** Inspecting `/robots.txt` revealed three restricted directories (`/patient/`, `/staff/`, and `/old/`). Navigating to `/patient/` confirmed open directory indexing (`Index of /patient/`), exposing `login.php`, `portal.php`, `download.php`, and `error_log`.
* **Authentication Bypass:** Submitting a single quote (`'`) on `/patient/login.php` triggered a verbose `mysqli_query()` syntax error. Using the SQL injection payload `admin'-- -` bypassed authentication completely, granting unauthorized access to `/patient/portal.php` and allowing the download of three encrypted patient pathology reports.

### 🔹 Milestone 2: PDF Encryption Analysis & Password Recovery
* **Encryption Inspection:** `ExifTool` confirmed that all three downloaded pathology reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`) were protected using **PDF Standard V2.3 (128-bit RC4)** encryption.
* **Dictionary Attack:** After extracting the `$pdf$` cryptographic hashes, dictionary attacks recovered all three passwords due to weak password complexity (`123456`, `password`, and `!@#$%^&` via `rockyou.txt`), exposing confidential patient laboratory records.

### 🔹 Milestone 3: Critical Server-Side Data Exposure
* **Database Backup Leak:** Accessing `/old/` (disclosed in `robots.txt`) revealed open directory indexing containing a publicly downloadable SQL database dump: `mediroza_db_backup_2019.sql`.
* **Impact:** The unauthenticated backup file exposed two complete tables (`staff` and `shareholders`), leaking personal identifiers, contact details, and monthly salaries (ZAR) for **30 hospital employees**, as well as complete equity ownership records for **10 shareholders**.

### 🔹 Milestone 4: Professional Pentest Reporting
* Compiled a comprehensive penetration testing report featuring an Executive Summary, 5-phase methodology, step-by-step proof of exploitation, CVSS v3.1 risk ratings, and a prioritized remediation roadmap.

---

## 📊 Summary of Identified Vulnerabilities

| ID | Vulnerability | CWE | CVSS v3.1 | Severity |
| :--- | :--- | :--- | :---: | :--- |
| **VULN-01** | SQL Injection — Authentication Bypass on Patient Portal | CWE-89 | **9.8** | 🔴 Critical |
| **VULN-02** | Publicly Exposed SQL Database Backup File (`/old/`) | CWE-538 | **9.1** | 🔴 Critical |
| **VULN-03** | Weak Encryption Passwords on Confidential Patient PDFs | CWE-521 | **7.5** | 🟠 High |
| **VULN-04** | Sensitive Internal Path Disclosure via `robots.txt` | CWE-538 | **5.3** | 🟡 Medium |
| **VULN-05** | Directory Listing Enabled on Web Server Directories | CWE-548 | **5.3** | 🟡 Medium |
| **VULN-06** | Username Enumeration on Patient Portal Login Form | CWE-204 | **5.3** | 🟡 Medium |
| **VULN-07** | Verbose PHP/MySQL Error Messages Exposed to End Users | CWE-209 | **3.1** | 🔵 Low |

---

## 🛡️ Key Remediation Recommendations

1. **Prevent SQL Injection:** Replace raw SQL string concatenation with **Parameterized Queries (Prepared Statements)** using PHP PDO or MySQLi (`bind_param()`).
2. **Secure Database Backups:** Immediately remove `mediroza_db_backup_2019.sql` and `/old/` from the public web root (`public_html`) and store backups in encrypted, non-web-accessible storage.
3. **Disable Directory Indexing:** Add `Options -Indexes` globally in `.htaccess` / LiteSpeed configuration.
4. **Enforce Strong Cryptography & Password Policies:** Require high-entropy, randomly generated passwords (12+ characters) for sensitive patient documents, or serve reports directly inside an authenticated portal session.
5. **Harden Error Handling & `robots.txt`:** Set `display_errors = Off` in `php.ini`, standardize generic login error messages, and remove sensitive internal paths from `robots.txt`.

---

## 📂 Repository Structure

```text
├── README.md                                        # Project overview & technical summary
├── Mediroza_Pentest_Report_Sanyam_Maurya.pdf        # Complete Penetration Testing Report
└── screenshots/                                     # Proof of Concept (PoC) evidence for M1–M3
