
# Vulnerabilities and Proposed Fixes
Capstone Project: Web Application Security Assessment and OWASP Vulnerability Testing
Targets: DVWA (127.0.0.1) and OWASP Juice Shop (127.0.0.1:3000)

## 1. SQL Injection -- DVWA (SQL Injection page)
Finding: User-supplied input was concatenated directly into SQL queries
without sanitization, allowing bypass (OR '1'='1) and data exfiltration
(UNION SELECT).
Fix: Use parameterized queries / prepared statements instead of string
concatenation. Apply input validation and least-privilege database
accounts.

## 2. SQL Injection -- Juice Shop (Login form)
Finding: The login query was similarly vulnerable, allowing full
authentication bypass (' OR 1=1--).
Fix: Same as above -- parameterized queries. Additionally, implement
rate-limiting and account lockout on repeated failed logins.

## 3. Reflected Cross-Site Scripting -- DVWA
Finding: User input was reflected back into the page without encoding,
allowing arbitrary JavaScript execution (<script>alert('XSS')</script>).
Fix: Encode all user-supplied output (HTML-entity encode <, >, &, etc.)
before rendering. Implement a Content Security Policy (CSP) header.

## 4. Stored Cross-Site Scripting -- DVWA
Finding: Malicious script submitted via the guestbook form was persisted
in the database and executed on every subsequent page load.
Fix: Sanitize and encode input before storage, not just before display.
Apply the same output-encoding and CSP measures as above.

## 5. Weak/Crackable Password Hashing -- DVWA
Finding: Password hashes extracted via SQL injection were unsalted MD5,
cracked instantly using hashcat and a common wordlist.
Fix: Use a modern, salted, slow hashing algorithm (bcrypt, Argon2, or
scrypt) instead of MD5.

## 6. Security Misconfiguration -- DVWA Security Level
Finding: Application was configured at "Low" security, disabling most
input validation and protections.
Fix: In production, never deploy with debug/testing configurations.
Apply strict input validation, CSRF tokens, and security headers by
default.

## 7. Admin Panel Access Control -- Juice Shop (positive finding)
Finding: Despite a successful authentication bypass, the /administration
panel correctly denied access, confirming proper role-based access
control on this specific resource.
Fix: None needed here -- flagged as a properly functioning control,
demonstrating the application's inconsistent security posture (strong in
one area, weak in others).
