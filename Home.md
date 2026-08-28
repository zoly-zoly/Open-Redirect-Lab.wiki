# Open Redirect Masterclass: Comprehensive Guide

Welcome to the official Wiki for the **Open Redirect Masterclass Suite**. This guide is designed to accompany the 10-level lab environment and provide in-depth theoretical understanding for each challenge.

## 🎯 About the Masterclass
This project is not just a collection of vulnerabilities; it is a pedagogical tool designed to bridge the gap between "finding a bug" and "understanding the underlying system mechanics" that cause security failures.

## 📓 Level-by-Level Theoretical Breakdown

| Level | Name | Security Concept |
| :--- | :--- | :--- |
| **1** | Direct Parameter Trust | Unvalidated Input Handling |
| **2** | Relative Path Validation | Browser/Backend Parser Mismatches |
| **3** | Whitelist Suffix Match | Regex Logic Flaws |
| **4** | URL Delimiter Confusion | Parser Differentials (PHP vs. Browser) |
| **5** | Parameter Confusion | Business Logic & Priority Flaws |
| **6** | DOM-Based Redirection | Client-Side Security & XSS |
| **7** | Unicode Homoglyphs | Character Normalization/Encoding |
| **8** | CRLF Header Injection | HTTP Response Splitting |
| **9** | SSRF Chaining | Backend Fetch Vulnerabilities |
| **10** | OAuth Token Theft | OAuth Implicit Grant Flaws |

---

### Detailed Walkthroughs

#### Phase 1: The Basics (Levels 1-2)
*   **Level 1:** Focuses on the absolute fundamentals: when an application echoes user input directly into an HTTP response header without any check, the application has no control over where the user lands.
*   **Level 2:** Demonstrates how developers try to use simple string checks (`strpos`) to enforce relative paths, only to be bypassed by the browser's aggressive URL normalization (treating `\` as `/`).

#### Phase 2: Parser Differentials (Levels 3-4)
*   **Level 3:** Explores the danger of incomplete regex. A check that merely verifies a string "ends with" a domain is not the same as verifying a fully qualified domain name.
*   **Level 4:** Dives into the heart of parser differentials. PHP’s `parse_url()` and browser URL engines have different RFC implementations. Exploiting these discrepancies is an advanced but highly effective technique.

#### Phase 3: Logical & Client-Side Flaws (Levels 5-7)
*   **Level 5:** Introduces parameter priority. Modern APIs often accept multiple ways to define a destination. If one is validated but another is used by the logic engine, an exploit is born.
*   **Level 6:** Shifts focus to the DOM. When redirection happens in JS, it bypasses server-side WAFs and opens the door to `javascript:` URI protocol usage, facilitating XSS.
*   **Level 7:** Introduces Unicode. It’s a battle of normalization—what does the backend see vs. what does the browser "fix" for the user?

#### Phase 4: Impact Escalation (Levels 8-10)
*   **Level 8:** Introduces Header Injection. By exploiting CRLF (`%0D%0A`), we split the HTTP response, allowing us to define headers the developer never intended.
*   **Level 9:** SSRF Chaining. Open Redirects act as a "proxy" for internal requests. If a server fetches a URL and follows redirects, you can force it to request internal-only metadata.
*   **Level 10:** The Final Boss. OAuth 2.0 depends on fragment preservation. Chaining an Open Redirect to redirect an OAuth callback allows for silent exfiltration of authorization tokens.

---

## 🛡️ Security Policy
As a reminder, this lab is **intentionally vulnerable**. 
1. **Always sandbox** this lab when running it.
2. **Do not use this code** in production applications.
3. Use this knowledge for **Ethical Bug Bounty Hunting and Authorized Pentesting only.**

---

*Documentation maintained by **Zoly**. Happy hunting!*