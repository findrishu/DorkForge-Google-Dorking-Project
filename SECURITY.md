# Security Policy

## Supported Versions

DorkForge is a client-side, single-page web application with no backend server or database.
The following table outlines which versions receive active security maintenance:

| Version | Supported |
|---|---|
| Latest (`main` branch) | ✅ Yes |
| Older / archived releases | ❌ No |

Please always use the **latest version** from the `main` branch or the latest GitHub release.

---

## Reporting a Vulnerability

We take the security of DorkForge seriously. If you believe you have found a security vulnerability in this project, **please do not open a public GitHub issue.**

### How to Report

Send your report via **one** of the following private channels:

- **GitHub Private Security Advisory**: Go to the repository → **Security** tab → **Report a vulnerability** (preferred)
- **Email**: [Add your security contact email here, e.g., `security@yourdomain.com`]

### What to Include in Your Report

Please use the template at the bottom of this document. Include as much of the following as possible:

- A clear description of the vulnerability
- The type of vulnerability (e.g., XSS, information disclosure, logic flaw)
- Step-by-step instructions to reproduce the issue
- Proof-of-concept code or screenshots (if applicable)
- The potential impact of the vulnerability
- Any suggested remediation

### What NOT to Submit Publicly

To protect users and the integrity of responsible disclosure, please **do not**:

- ❌ Post vulnerability details in GitHub Issues, Discussions, or Pull Requests
- ❌ Tweet, blog, or publicly disclose the vulnerability before it has been fixed
- ❌ Share details in public Discord servers, forums, or community channels
- ❌ Send reports to third parties before notifying us first

---

## Responsible Disclosure Rules

By reporting a vulnerability to us, you agree to the following responsible disclosure terms:

1. **Give us time** — Allow a reasonable remediation period (target: 30–90 days) before any public disclosure
2. **No exploitation** — Do not exploit the vulnerability beyond what is minimally necessary to demonstrate it exists
3. **No data access** — Do not access, modify, delete, or exfiltrate any user data as part of your testing
4. **No service disruption** — Do not perform Denial of Service attacks, spam, or actions that could degrade service for others
5. **Act in good faith** — We commit to acknowledging your report promptly and working with you in good faith to resolve the issue

---

## No Illegal Testing Statement

> **⚠️ IMPORTANT:**
>
> This project is a **client-side HTML/CSS/JavaScript tool only**. It has no backend, API, or database infrastructure to attack.
>
> You **must not** perform any testing of this tool or its output on systems that you do not own or have explicit, written authorization to test. The authors of DorkForge do not authorize, condone, or accept any responsibility for unauthorized testing, scanning, or reconnaissance conducted using output from this tool.
>
> Any misuse of this tool to conduct unauthorized access against third-party systems is a violation of this project's terms, applicable laws including the Computer Fraud and Abuse Act (CFAA) and the UK Computer Misuse Act, and the Google Terms of Service.

---

## Expected Response Timeline

| Stage | Target Timeline |
|---|---|
| Acknowledgment of your report | Within 3–7 business days |
| Initial assessment and triage | Within 14 business days |
| Status update | Within 30 business days |
| Fix and public disclosure (coordinated) | Within 30–90 days (severity dependent) |

> **Note**: DorkForge is an open-source side project maintained by a single developer. Response times are best-effort and may vary. Thank you for your patience and understanding.

---

## Scope of Security Reports

### In Scope

The following types of issues are **valid** for reporting:

- **Cross-Site Scripting (XSS)** — Any reflected or stored XSS in the application
- **Information disclosure** — Any unintended exposure of sensitive project information
- **Logic flaws** — Any bypass of the authorization scope enforcement logic
- **Content Security Policy (CSP) gaps** — Any missing or weak CSP headers when hosted on GitHub Pages

### Out of Scope

The following are **not valid** vulnerability reports for this project:

- Issues in third-party libraries or CDNs not controlled by this project
- Google's own search behavior or indexing policies
- User-reported misuse of the tool (report misuse to local law enforcement)
- Theoretical vulnerabilities with no practical attack scenario
- Social engineering attacks against the author
- Rate limiting or brute force (this tool has no login or API)

---

## Safe Vulnerability Report Template

Please copy and use this template when submitting your report:

```
**Vulnerability Report — DorkForge**

**Reporter**: [Your name or GitHub handle — optional, can be anonymous]
**Date**: [YYYY-MM-DD]
**Severity** (self-assessed): [Critical / High / Medium / Low / Informational]

**Summary**:
[One-paragraph description of the vulnerability]

**Affected Component**:
[e.g., index.html — output generation logic; or: GitHub Pages deployment]

**Steps to Reproduce**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected Behavior**:
[What should happen]

**Actual Behavior**:
[What actually happens]

**Proof of Concept**:
[Code snippet, screenshot, or video demonstrating the issue]

**Potential Impact**:
[What could an attacker do with this vulnerability?]

**Suggested Fix** (optional):
[Any remediation ideas you have]
```

---

## Hall of Fame

We are grateful to security researchers who responsibly disclose vulnerabilities.
Verified, in-scope reporters may be acknowledged here with their permission.

| Researcher | Issue | Date |
|---|---|---|
| — | — | — |

---

*Thank you for helping keep DorkForge and the broader security community safe.*
