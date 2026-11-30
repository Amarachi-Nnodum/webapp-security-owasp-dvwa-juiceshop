
# OWASP Vulnerability Assessment Checklist
Capstone Project: Web Application Security Assessment and OWASP Vulnerability Testing
Targets: DVWA (127.0.0.1) and OWASP Juice Shop (127.0.0.1:3000)

| OWASP Category                                        | Tested | Vulnerable?         | Application      | Evidence |
|---|---|---|---|---|
| A03:2021 - Injection (SQL Injection)                  | Yes | Yes                    | DVWA, Juice Shop | sqli_baseline.png, sqli_or_injection.png, sqli_union_injection.png, juiceshop_login_bypass.png |
| A03:2021 - Injection (XSS - Reflected)                | Yes | Yes                    | DVWA             | xss_reflected_alert.png |
| A03:2021 - Injection (XSS - Stored)                   | Yes | Yes                    | DVWA             | xss_stored_alert.png |
| A07:2021 - Identification and Authentication Failures | Yes | Yes                    | Juice Shop       | juiceshop_login_bypass.png |
| A01:2021 - Broken Access Control                      | Yes | No (properly enforced) | Juice Shop       | juiceshop_admin_blocked.png |
| A05:2021 - Security Misconfiguration                  | Yes | Yes                    | DVWA             | dvwa_security_misconfiguration.png |
| A02:2021 - Cryptographic Failures (weak hashing)      | Yes | Yes                    | DVWA             | hashcat_crack_result.png |
| A08:2021 - Software and Data Integrity Failures       | Not tested |               - |                - | - |
| A09:2021 - Security Logging and Monitoring Failures   | Not tested |               - |                - | - |
| A10:2021 - Server-Side Request Forgery                | Not tested |               - |                - | - |
