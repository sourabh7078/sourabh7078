# Sourabh Kumar Saw

### SOC Analyst | Security Engineer | SIEM | Detection Engineering

**System Engineer · Kolkata, India · Open to Cybersecurity Opportunities**

[LinkedIn](https://www.linkedin.com/in/sourabh7070/) | [GitHub](https://github.com/sourabh7078) | [NetSecureX](https://github.com/sourabh7078/netsecurex)

## About Me

I am an IT infrastructure and cybersecurity professional with 3 years of IT experience, currently working as a System Engineer at Precision Techserve Pvt. Ltd., supporting ITC Limited.

My experience includes Windows administration, endpoint security, Active Directory, patch management, network troubleshooting, and enterprise IT support.

I build security monitoring labs and Python-based security applications to develop practical skills in threat detection, incident investigation, vulnerability management, and security automation.

I hold EC-Council CPENT and LPT Master certifications and am actively pursuing opportunities as a **SOC Analyst or Security Engineer**.

## Technical Expertise

| Domain | Skills & Technologies |
|---|---|
| SIEM & SOC | Splunk Enterprise, Wazuh, SPL, Alert Investigation |
| Detection Engineering | Event Correlation, Custom Rules, Threshold Tuning, Threat Hunting |
| Endpoint Security | Sysmon, Windows Event Logs, PowerShell Logging, Endpoint Monitoring |
| Security Engineering | Python, Flask, REST APIs, RBAC, MFA, Security Automation |
| Vulnerability Management | CVSS, CVE, NVD, Risk Assessment, Remediation Reporting |
| Identity & Access Management | Active Directory, Group Policy, User Access Management |
| Network Security | TCP/IP, DNS, DHCP, Wireshark, Nmap |
| Operating Systems | Windows 11, Windows Server, Ubuntu, Kali Linux |
| Security Frameworks | MITRE ATT&CK, Cyber Kill Chain |
| Development & Infrastructure | Git, GitHub, Docker, SQLite, VMware |

## Featured Cybersecurity Projects

### 01. [Splunk SOC Analyst Home Lab](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab)

**SIEM Administration · Detection Engineering · Incident Investigation**

A 30-day practical SOC project built around Splunk Enterprise to develop security monitoring and investigation skills across Windows and Linux environments.

**Project achievements**

- Completed and documented 21 of 30 core lab days (70%) and published 60 `.spl` files.
- Integrated Windows 11, Windows Server, Ubuntu, and Kali Linux log sources.
- Configured Universal Forwarders and centralized log collection.
- Developed SPL searches for brute-force attempts, password spraying, and distributed authentication failures.
- Established a seven-day authentication baseline for initial detection thresholds.
- Successfully validated four synthetic authentication detection scenarios.
- Investigated encoded PowerShell execution and parent-child process relationships.
- Documented investigation timelines, findings, and MITRE ATT&CK mappings.
- [Day 20](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab/blob/main/Day-20/Notes/Investigation-Report.md) — Traced outbound TCP connections to PowerShell by matching Sysmon events 1 and 3 on hostname and `ProcessGuid`, accounting for PID reuse.
- [Day 21](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab/blob/main/Day-21/Notes/Alert-Configuration.md) — Validated a scheduled Splunk alert for three or more failed Windows logons (Event ID 4625) in five minutes.
- Investigated [four failed logons followed by a successful logon](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab/blob/main/Day-21/Notes/Incident-Report.md) and wrote a [SOC triage playbook](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab/blob/main/Day-21/Notes/SOC-Triage-Playbook.md).

#### Featured Investigation — Suspicious PowerShell Execution

Correlated three PowerShell processes across three independent Windows event sources.

| Event Source | Event ID | Investigation Purpose |
|---|---|---|
| Sysmon | 1 | Process creation and parent-child relationships |
| Windows Security | 4688 | Process execution auditing |
| PowerShell Operational | 4104 | Script block analysis |

Normalized process IDs, compared timestamps, and examined decoded script content to establish the execution timeline.

**Investigation outcome:** Confirmed authorized benign test activity and documented the evidence supporting case closure.

[Investigation Report](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab/blob/main/Day-19/Notes/Investigation-Report.md) · [SPL Correlation Query](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab/blob/main/Day-19/SPL/Final-Correlation-Summary.spl) · [Authentication Detection Results](https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab/blob/main/Day-18/Notes/Day18-Result-Note.md)

---

### 02. [NetSecureX — Network Vulnerability Scanner & Security Dashboard](https://github.com/sourabh7078/netsecurex)

**Security Engineering · Python Development · Vulnerability Management**

Developed a Python and Flask-based security assessment platform for authorized network environments, combining vulnerability identification, risk prioritization, access control, and automated reporting.

**Key engineering features**

- **Risk Scoring** — Implemented CVSS-weighted host risk scoring with exposure-based weighting.
- **Role-Based Access Control** — Implemented separate permissions for administrators, analysts, and viewers.
- **Authentication Security** — Added two-factor authentication, login lockout, and audit logging.
- **Vulnerability Intelligence** — Integrated offline vulnerability signatures and optional NVD/CVE lookups.
- **Change Detection** — Compared successive assessments to identify new and resolved findings.
- **Security Alerts** — Implemented email and webhook notifications for newly identified critical findings.
- **Automated Reporting** — Generated Word reports containing executive summaries, technical findings, risk assessments, and remediation recommendations.
- **Security Testing** — Developed automated tests covering authentication, authorization, risk scoring, and application security controls.

**Technology Stack**

`Python` `Flask` `SQLAlchemy` `SQLite` `Docker` `Chart.js` `Pytest` `Nmap`

[Source Code](https://github.com/sourabh7078/netsecurex) · [Risk Engine](https://github.com/sourabh7078/netsecurex/blob/main/risk_engine.py) · [Security Tests](https://github.com/sourabh7078/netsecurex/blob/main/tests/test_security_features.py) · [Report Generator](https://github.com/sourabh7078/netsecurex/blob/main/report_generator.py)

---

### 03. [Wazuh SOC Analyst Home Lab](https://github.com/sourabh7078/Wazuh-SOC-Analyst)

**Endpoint Security · Security Monitoring · Alert Investigation**

Built a virtualized security monitoring environment using Wazuh to practice centralized endpoint monitoring, security event analysis, and detection rule validation.

**Project achievements**

- Deployed and monitored a Wazuh manager and dashboard.
- Enrolled Windows 11, Ubuntu, and Kali Linux endpoints.
- Verified agent connectivity and security event collection.
- Integrated Sysmon telemetry for enhanced endpoint visibility.
- Validated Windows process creation auditing using Event ID 4688.
- Worked with custom Wazuh rules and alert investigation workflows.
- Documented an evidence inventory covering 242 screenshots across 22 capture dates.

[Project Repository](https://github.com/sourabh7078/Wazuh-SOC-Analyst) · [Evidence Index](https://github.com/sourabh7078/Wazuh-SOC-Analyst/blob/main/evidence/DATE-WISE-INDEX.md)

---

## Certifications & Training

- **Licensed Penetration Tester (LPT) Master** — EC-Council
- **Certified Penetration Testing Professional (CPENT)** — EC-Council
- Cyber Security Associate — Codevirus Security
- Advanced Certification Program in Cyber Security and Ethical Hacking — Intellipaat

## Professional Experience

| Position | Organization | Duration |
|---|---|---|
| System Engineer | Precision Techserve Pvt. Ltd. — Client ITC Limited | Jul 2026 – Present |
| Desktop Support Engineer | ICICI Lombard — Contract Assignment | Feb 2025 – Jun 2026 |
| IT Executive | Micro Network India Pvt. Ltd. | Dec 2023 – Jan 2025 |

My professional background in enterprise IT infrastructure complements my hands-on cybersecurity projects, particularly in endpoint management, identity administration, patching, and incident troubleshooting.

## Current Focus

- SOC L1/L2 operations and incident response
- SIEM detection engineering and alert tuning
- Windows security and Active Directory monitoring
- Threat hunting and MITRE ATT&CK mapping
- Security automation with Python and PowerShell
- Vulnerability management and remediation tracking

## Career Interests

I am open to opportunities in the following roles.

- SOC Analyst — L1/L2
- Security Engineer
- Cybersecurity Analyst
- SIEM Analyst
- Vulnerability Assessment Analyst

**Preferred Locations** — Kolkata, Delhi NCR, Gurugram, Noida

## Connect With Me

- [LinkedIn — Sourabh Kumar Saw](https://www.linkedin.com/in/sourabh7070/)
- [GitHub — sourabh7078](https://github.com/sourabh7078)

---

*All cybersecurity projects are developed for educational purposes, defensive security research, and authorized testing environments.*
