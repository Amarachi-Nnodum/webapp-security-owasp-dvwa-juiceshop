
# Web Application Security Assessment and OWASP Vulnerability Testing

**Project:** Cybersecurity Capstone — Security Assessment and Penetration Testing
of a Vulnerable Web Application Using the OWASP Testing Methodology
**Prepared by:** Nnodum Amarachi Augustina
**Targets:** DVWA (127.0.0.1) and OWASP Juice Shop (127.0.0.1:3000)
**Date:** November 2026

Evidence referenced throughout this report is available in the
`/screenshots` and `/reports` folders of this repository.

---

## 1. Executive Summary

This report documents a web application security assessment conducted
against two deliberately vulnerable applications, DVWA and OWASP Juice
Shop, running locally via Docker on Kali Linux. The assessment followed
the OWASP Testing Methodology, covering reconnaissance, SQL injection,
cross-site scripting, authentication and access control testing, and
security misconfiguration review.

Seven distinct findings were identified, six of which were successfully
exploited with proof-of-concept demonstrations: SQL injection on both
applications (including full data exfiltration and password hash
cracking), reflected and stored XSS, an authentication bypass, and a
security misconfiguration. One additional test (Juice Shop's admin panel
access control) confirmed a properly functioning security control,
illustrating the application's inconsistent security posture.

## 2. Scope and Methodology

**Scope:** Two local web applications, isolated to localhost
(127.0.0.1), with no external network exposure.

**Lab environment:**
- DVWA — running via Docker, accessible at 127.0.0.1:80
- OWASP Juice Shop — running via Docker, accessible at 127.0.0.1:3000
- Kali Linux as the testing platform

**Tools used:**
- Kali Linux
- Burp Suite Community Edition — traffic interception and reconnaissance
- Nmap — service identification
- Hashcat — password hash cracking
- Browser Developer Tools

**Methodology stages (OWASP Testing Methodology):**
1. Reconnaissance
2. Vulnerability identification
3. SQL injection testing
4. Cross-site scripting (XSS) testing
5. Authentication and access control testing
6. Security misconfiguration review
7. Documentation and remediation

## 3. Web Application Architecture

See `screenshots/webapp-architecture-diagram.png` for the full diagram.
Both applications run as isolated Docker containers on Kali Linux,
accessed via Firefox and proxied through Burp Suite for traffic analysis.

## 4. Reconnaissance

Nmap was used to confirm both applications' running services:
- Port 80: Apache httpd 2.4.25 (DVWA)
- Port 3000: Node.js/Express application (OWASP Juice Shop), fingerprinted
  via HTTP response headers including the application's title and
  security headers (X-Content-Type-Options, X-Frame-Options).

Burp Suite was used to intercept live traffic and build a map of the
applications' structure via its HTTP history.

See: `screenshots/nmap_webapps_recon.png`, `screenshots/burp_intercept.png`,
`screenshots/burp_http_history.png`

## 5. SQL Injection Findings

### 5.1 DVWA — SQL Injection Page
A baseline query (`1`) returned a single user record as expected.
Submitting `1' OR '1'='1` returned all five users in the database,
confirming the application builds queries via unsanitized string
concatenation. A follow-up UNION-based payload
(`1' UNION SELECT user, password FROM users-- -`) successfully extracted
every username and password hash from the database.

The extracted hash `5f4dcc3b5aa765d61d8327deb882cf99` was cracked in
under one second using Hashcat against the rockyou.txt wordlist,
revealing the plaintext password "password" — demonstrating the
real-world impact of combining SQL injection with weak password hashing.

See: `screenshots/sqli_baseline.png`, `screenshots/sqli_or_injection.png`,
`screenshots/sqli_union_injection.png`, `screenshots/hashcat_crack_result.png`

### 5.2 OWASP Juice Shop — Login Form
Submitting `' OR 1=1--` in the email field with an arbitrary password
successfully bypassed authentication, logging in as the first user in
the database without valid credentials.

See: `screenshots/juiceshop_login_bypass.png`

## 6. Cross-Site Scripting (XSS) Findings

### 6.1 Reflected XSS — DVWA
Submitting `<script>alert('XSS')</script>` in the XSS (Reflected) form
executed immediately as JavaScript in the browser, confirming the
application reflects unsanitized user input directly into the page.

See: `screenshots/xss_reflected_alert.png`

### 6.2 Stored XSS — DVWA
The same payload submitted via the guestbook-style XSS (Stored) form
was persisted in the database and executed automatically on every
subsequent page load, confirming a more severe, persistent variant of
the vulnerability affecting any future visitor to the page.

See: `screenshots/xss_stored_alert.png`

## 7. Authentication and Access Control Testing

The Juice Shop login bypass (Section 5.2) confirmed an authentication
failure. As a follow-up access control test, an attempt was made to
directly access the Juice Shop administration panel
(`/#/administration`) while authenticated via the bypass. This was
correctly blocked ("You are not allowed to access this page!"),
confirming that role-based access control is properly enforced on this
specific resource despite the authentication weakness upstream.

See: `screenshots/juiceshop_admin_blocked.png`

## 8. Security Misconfiguration

DVWA was configured at its "Low" security level throughout testing,
which intentionally disables most input validation and protective
controls. This setting itself represents the class of misconfiguration
responsible for the exploitability of the SQL injection and XSS findings
above — a production system left in a similarly permissive configuration
would be equally vulnerable.

See: `screenshots/dvwa_security_misconfiguration.png`

## 9. OWASP Vulnerability Assessment Checklist

A full checklist mapping each finding to its OWASP Top 10 (2021) category
is provided in `reports/owasp-checklist.md`.

## 10. Remediation Recommendations

Full remediation recommendations for each finding are provided in
`reports/remediation-recommendations.md`. Key priorities, in order:

1. Replace all raw SQL string concatenation with parameterized queries
   across both applications — this single fix eliminates every SQL
   injection finding in this report.
2. Implement output encoding and a Content Security Policy to eliminate
   both reflected and stored XSS.
3. Replace MD5 password hashing with a modern, salted algorithm
   (bcrypt, Argon2, or scrypt).
4. Ensure production deployments never run with testing-level security
   configurations.

## 11. Conclusion

This assessment confirmed that both DVWA and OWASP Juice Shop contain
multiple critical, easily exploitable web application vulnerabilities,
consistent with their purpose as intentionally vulnerable training
platforms. SQL injection was successfully demonstrated on both
applications, including full credential extraction and password
cracking on one. Both reflected and stored XSS were confirmed. An
authentication bypass was achieved on Juice Shop, though a subsequent
access control check on its admin panel was properly enforced,
illustrating that security posture can be inconsistent even within a
single application. The remediation steps outlined in this report, if
applied, would eliminate every identified vulnerability while preserving
the correctly functioning access control observed in Section 7.
