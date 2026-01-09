# FUTURE_CS_01
# 🛡️ DVWA Vulnerability Assessment & Penetration Test

**Date:** December 2025
**Target:** Damn Vulnerable Web Application (DVWA) [TryHackMe Instance]  
**Category:** Web Application Security / Ethical Hacking  

## 🔍 Project Overview
This project involves a comprehensive vulnerability assessment and penetration test of the **Damn Vulnerable Web Application (DVWA)**. The goal was to identify, exploit, and document security flaws using industry-standard tools and methodologies, mapping findings to the **OWASP Top 10** standards.

This assessment was conducted as part of a cybersecurity internship to simulate a real-world engagement, focusing on input validation failures and server-side injection attacks.

## 🎯 Objectives
* Perform ethical hacking techniques to exploit common web vulnerabilities.
* Analyze the impact of **Injection** attacks (SQLi, XSS, Command Injection).
* Document findings with Proof of Concept (PoC) and remediation strategies.
* Produce a professional **Security Assessment Report**.

## 🛠️ Tools Used
* **Burp Suite Community:** for traffic interception and request manipulation.
* **OWASP ZAP:** for automated scanning.
* **TryHackMe AttackBox:** for the testing environment.
* **Manual Testing:** for logic-based exploitation.

## 🚨 Key Findings (Vulnerabilities Exploited)
During the assessment, **4 High/Critical severity vulnerabilities** were successfully identified and exploited:

1.  **SQL Injection (Union-Based):**
    * *Impact:* Full database dump (all user credentials exposed).
    * *Severity:* **CRITICAL**
2.  **Command Injection:**
    * *Impact:* Remote Code Execution (RCE) allowing access to `/etc/passwd`.
    * *Severity:* **CRITICAL**
3.  **Reflected Cross-Site Scripting (XSS):**
    * *Impact:* Session Hijacking via malicious JavaScript payload.
    * *Severity:* **HIGH**
4.  **Blind SQL Injection (Boolean-Based):**
    * *Impact:* Data exfiltration via True/False logic tests.
    * *Severity:* **HIGH**

## 📊 OWASP Top 10 Compliance Status
| OWASP Category | Vulnerability Found? | Status |
| :--- | :--- | :--- |
| **A01: Broken Access Control** | No (Not Tested) | ⚪ N/A |
| **A03: Injection** | **YES (SQLi, Cmd Inj, XSS)** | 🔴 **FAILED** |
| **A05: Security Misconfiguration** | Yes (Verbose Errors) | 🔴 **FAILED** |
| **A08: Software & Data Integrity** | No | 🟢 **Pass** |
| **A10: SSRF** | No | 🟢 **Pass** |

*(Note: The assessment primarily focused on Input Validation testing within the A03 category.)*

## 📂 Deliverables
* 📄 **[Download Full Security Assessment Report (PDF)]** 
* 📸 **Screenshots:** Proof of Concept images are included within the report.

## 💡 Conclusion & Remediation
The assessment concluded that the application is **highly vulnerable** to injection attacks due to a lack of input sanitization. The primary recommendation is to implement **Prepared Statements (Parameterized Queries)** for all database interactions and strict **Input Validation/Output Encoding** to prevent XSS and Command Injection.

---

### ⚠️ Disclaimer
*This project was performed on a legally authorized test environment (DVWA on TryHackMe) for educational purposes only. All testing was conducted in an isolated lab environment.*
