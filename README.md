# Mediroza General Hospital — Penetration Testing Portfolio

> **Educational portfolio project.** This repository contains a sanitized summary of an authorized black-box penetration testing exercise completed as part of the Networkwalks Cybersecurity & Ethical Hacking Programme (Batch B083).

## Project overview

The exercise assessed a training web application and documented weaknesses in authentication, document protection, directory configuration and backup-file exposure. The assessment followed the four milestones in the project brief: initial access, PDF security assessment, sensitive-data exposure analysis, and professional reporting.

**Engagement details**

- Client name used in the training brief: Mediroza General Hospital
- Target used in the exercise: `https://medirozahospital.com`
- Assessment type: Black-box penetration test
- Duration in the brief: 5 days
- Environment: Instructor-authorized training engagement
- Operating system: Kali Linux (Oracle VirtualBox)

## Milestones

### M1 — Initial access

Assessed the Patient Portal authentication flow and documented an SQL injection authentication-bypass issue. Evidence in the report includes sanitized request/response observations.

### M2 — PDF security assessment

Assessed password protection on three retrieved training PDF files. The report documents hash extraction and offline dictionary-based password auditing. Recovered passwords and patient-document contents are deliberately excluded from this public repository.

### M3 — Sensitive-data exposure

Identified unrestricted directory listing and a publicly reachable legacy SQL backup in the training environment. The backup contained staff and shareholder tables. Individual records, salary details, personal identifiers and shareholder details are not published here.

### M4 — Reporting

Prepared a penetration testing report describing the findings, severity, impact, evidence and remediation recommendations.

## Findings summarized

| Finding | Severity | Summary |
|---|---|---|
| SQL injection authentication bypass | High | The Patient Portal login accepted crafted input that bypassed authentication. |
| Weak PDF password protection | Medium | Password protection on training PDFs was susceptible to offline dictionary-based auditing. |
| Unrestricted directory listing | Medium | Directory indexes exposed application paths and revealed the legacy backup filename. |
| Publicly accessible SQL backup | Critical | An unauthenticated backup download exposed staff and shareholder datasets in the training environment. |

Severity labels reflect the assessment report and training context; they are not a claim about any live production system.

## Tools used

- Kali Linux
- Burp Suite
- John the Ripper
- `pdf2john.py`
- Linux command-line utilities

## Repository contents

```text
mediroza-hospital-pentest/
├── README.md
├── Mediroza-Pentest-Portfolio-Report.pdf
└── evidence/
    ├── old-directory-listing.png
    └── sql-dump-evidence-redacted.png
```

## Remediation themes

- Use parameterized SQL queries and safe input handling.
- Disable directory indexing on application directories.
- Store backups outside the web root and protect them with strict access controls.
- Enforce server-side authorization on every restricted resource.
- Use strong, appropriately managed encryption for sensitive documents.
- Add deployment checks to prevent backups, logs and configuration files from being published.

## Evidence and privacy notice

This is a **public, sanitized portfolio copy**. It intentionally excludes patient reports, recovered passwords, raw database backups, personal identifiers, individual payroll data, shareholder records, cookies, session tokens and credentials. The screenshots included in `evidence/` are limited to the supporting visual proof and have been sanitized where necessary.

The original project brief was marked confidential and is therefore not included. Do not upload raw captures, unredacted reports, or training datasets to a public repository.

## Disclaimer

This repository documents an authorized educational exercise. It is provided for learning and portfolio purposes only. Do not test systems without explicit written permission from their owners.
