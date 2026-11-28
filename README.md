# Mediroza General Hospital — Penetration Testing Portfolio Project

**Type:** Black-box Web Application Penetration Test (Internship Engagement)
**Platform:** Networkwalks Penetration Testing Program
**Role:** Penetration Tester
**Duration:** 5 Days
**Status:** ✅ Completed

> ⚠️ **Scope & Ethics Note**
> This project was performed against a target provided by **Networkwalks** for educational purposes only, under written authorization from the platform. No real organization, patient, or individual's data was involved at any point. In line with responsible disclosure practice, specific exploit payloads, cracked credentials, raw extracted data, and other sensitive proof-of-concept details have been intentionally excluded or redacted from this public repository. The full technical write-up, including proof-of-concept evidence, was submitted privately as the engagement deliverable.

---

## 📋 Overview

This repository documents my approach to a 5-day black-box penetration test against a simulated hospital web application, completed as part of the Networkwalks training program. The engagement followed a realistic client scenario: identify and exploit vulnerabilities, document findings professionally, and deliver a client-ready penetration testing report.

## 🎯 Engagement Milestones

| # | Milestone | Objective |
|---|---|---|
| M1 | Initial Access | Identify and exploit a vulnerability to gain unauthorized access to a restricted area of the application |
| M2 | Data Extraction | Recover and decrypt protected files obtained during M1 |
| M3 | Critical Exposure | Identify a secondary data exposure via metadata/artifact analysis |
| M4 | Reporting | Produce a professional, client-ready penetration testing report |

## 🛠️ Tools & Techniques Used

- **Reconnaissance:** `nmap`, `whatweb`
- **Content Discovery:** `gobuster`, `ffuf` (with wildcard/soft-404 calibration)
- **Proxy / Manual Testing:** OWASP ZAP, Burp Suite
- **Exploitation:** Manual SQL injection testing & verification
- **Password Cracking:** John the Ripper
- **Metadata Analysis:** ExifTool

## 🔍 Methodology

1. **Reconnaissance** — DNS, port scanning, and technology fingerprinting
2. **Content Discovery** — Directory/file enumeration, with false-positive calibration against the target's soft-404 behavior
3. **Vulnerability Scanning** — Automated scanning (ZAP, nmap NSE) cross-checked manually to rule out false positives
4. **Manual Exploitation** — Targeted manual testing to confirm and exploit real vulnerabilities
5. **Post-Exploitation & Reporting** — Evidence collection and professional report writing

## 🔑 Key Findings (Summary)

| Finding | Severity | Status |
|---|---|---|
| SQL Injection → Authentication Bypass | 🔴 Critical | Confirmed & Exploited |
| Critical Data Exposure via Exposed Database Backup | 🔴 Critical | Confirmed & Exploited |
| Verbose Error Message Disclosure | 🟠 Medium | Confirmed |
| Absence of Anti-CSRF Tokens | 🟠 Medium | Confirmed |
| CSP Misconfiguration | 🟡 Low | Confirmed |
| Server Technology Version Disclosure | 🟡 Low | Confirmed |
| Bot-Detection Middleware Present | 🔵 Informational | Confirmed (positive control) |

A notable part of this engagement was **identifying and documenting automated-scanner false positives** (e.g., a Spring4Shell alert on a confirmed PHP/MySQL stack) rather than reporting every raw tool output at face value — a key skill in producing a credible, professional deliverable.

### 🔗 Finding Chain Highlight

What made this engagement interesting was how the findings connected into a single attack narrative rather than existing as isolated bugs:

```
SQL Injection (auth bypass)
   → Unauthorized access to protected file-download area
   → Retrieval of 3 password-protected files
   → Password cracking (John the Ripper)
   → Metadata analysis of decrypted files (ExifTool)
   → Discovery of a legacy, unauthenticated directory referenced in file metadata
   → Retrieval of an exposed internal data backup from that directory
```

Each step's evidence directly informed the next — a good example of the "think like an attacker, pivot on every lead" mindset over just running tools in isolation. Specific file paths, filenames, and extracted data are withheld from this public repository per the Scope & Ethics note above.

*Full technical detail, proof-of-concept payloads, and remediation guidance are documented in the private client-style report and withheld from this public repository.*

## 📸 Screenshots

Evidence screenshots are stored in [`/screenshots`](./screenshots). New screenshots can be added and automatically indexed into this README using the helper script below.

<!-- SCREENSHOTS:START -->
<!-- Screenshots are inserted below this line automatically by scripts/add_screenshot.py -->
<!-- SCREENSHOTS:END -->

## 📁 Repository Structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── screenshots/        # Sanitized evidence screenshots
│   └── .gitkeep
└── scripts/
    └── add_screenshot.py   # Helper script to add & index screenshots
```

## 🧰 Using the Screenshot Script

```bash
python3 scripts/add_screenshot.py /path/to/your/screenshot.png "Finding 1 - SQL Injection Error Disclosure"
```

This will:
1. Copy the image into `screenshots/`, renamed sequentially (e.g., `01-finding-1-sql-injection-error-disclosure.png`)
2. Automatically insert a Markdown image embed + caption into this README between the `SCREENSHOTS:START` / `SCREENSHOTS:END` markers

See [`scripts/add_screenshot.py`](./scripts/add_screenshot.py) for details.

## 📚 Skills Demonstrated

- Black-box web application penetration testing methodology
- Manual SQL injection discovery, verification, and exploitation
- Distinguishing genuine vulnerabilities from automated-scanner false positives
- Password hash cracking (John the Ripper)
- Metadata forensics (ExifTool) leading to discovery of a secondary, unrelated exposure
- Chaining findings across multiple tools into a single coherent attack narrative
- Professional security report writing (executive summary, risk rating, remediation)

## 📄 Full Report

The complete, detailed penetration testing report — including proof-of-concept payloads, exploitation steps, and remediation recommendations — was produced as the formal engagement deliverable and is available upon request for professional review (e.g., recruiters, hiring managers).

---
*Completed as part of the [Networkwalks](https://networkwalks.com) Penetration Testing training program. This project is for educational purposes only.*
