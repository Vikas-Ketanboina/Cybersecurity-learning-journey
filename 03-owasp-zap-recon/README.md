# Web Application Reconnaissance & Security Assessment (OWASP ZAP)

An independent web application security assessment conducted on **OWASP Juice Shop** during my internship at **NewtonAI Technologies**. Using **OWASP ZAP v2.17.0**, this lab combined passive reconnaissance, AJAX Spider crawling, manual session exploration, and active scanning to identify **19 total vulnerabilities** mapped to the OWASP Top 10.

## Environment & Tools
- **Target:** OWASP Juice Shop (`http://localhost:3000`)
- **Deployment:** Local Docker Desktop (`docker run --rm -p 3000:3000 bkimminich/juice-shop`)
- **Scanner:** OWASP Zed Attack Proxy (ZAP) v2.17.0

## Testing Methodology
1. **Passive Reconnaissance:** Captured baseline traffic to check server disclosures and missing HTTP security headers.
2. **AJAX Spider Execution:** Crawled asynchronous JavaScript routes with a headless Chrome instance.
3. **Manual Session Interception:** Submitted search queries, dummy registrations, and form inputs to populate the proxy map.
4. **Active Scanning:** Fired injection payloads against mapped parameters to identify server-side input handling flaws.

## Top 5 Findings & Remediation Summary
| # | Vulnerability | Severity | CWE / OWASP | Key Fix |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **SQL Injection (SQLi)** on `/rest/user/login` (`email`) | **High** | CWE-89 / A03:2021 | Use **parameterized queries** via Sequelize ORM instead of string concatenation |
| 2 | **JWT Stored in Browser `localStorage`** | **Medium** | CWE-200 / A01–A02:2021 | Move JWTs to server-set cookies with `Secure; HttpOnly; SameSite=Strict` |
| 3 | **Missing Content Security Policy (CSP)** | **Medium** | CWE-693 / A05:2021 | Add `Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none';` |
| 4 | **Missing Anti-Clickjacking Protection** | **Medium** | CWE-1021 / A05:2021 | Enforce `X-Frame-Options: SAMEORIGIN` (or CSP `frame-ancestors`) |
| 5 | **Missing HSTS Header** | **Low** | CWE-523 / A05:2021 | Add `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` |

## Key Evidence
- Confirmed SQLi on the login endpoint via a raw `500 Internal Server Error` exposing `SQLITE_ERROR` syntax details after testing single-quote (`'`) and boolean payloads.

## Report
- Full assessment report with ZAP screenshots, alert breakdowns, and code fixes: `Web application Reconnaissance Internship.pdf`
