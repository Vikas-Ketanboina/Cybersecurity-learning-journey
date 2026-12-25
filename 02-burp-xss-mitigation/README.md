# Cross-Site Scripting (XSS) Detection & Mitigation

A web application security assessment conducted during my internship at **NewtonAI Technologies** on **OWASP Juice Shop**. The objective was to identify, exploit, analyze, and propose mitigations for Reflected XSS vulnerabilities using **Burp Suite**.

## Environment & Tools
- **OS:** Kali Linux (VMware)
- **Target:** OWASP Juice Shop (`http://localhost:3000/#/search`)
- **Affected Parameter:** `q` (Search Query)
- **Tools:** Docker, Burp Suite

## Testing Methodology & Finding
- **Vulnerability:** Reflected XSS (High Severity)
- **Filter Bypass:** Standard `<script>` tags were blocked/rendered as plain text by the application framework. Bypassed frontend sanitization using an image event-handler payload (`onerror`).
- **Traffic Analysis:** Intercepted HTTP responses in Burp Suite and confirmed the server reflected user input without HTML entity encoding.

### Proof of Concept (PoC)
```html
<img src=x onerror=alert('XSS_Success')>
