# 🔐 Basic Vulnerability Assessment Using OpenVAS

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Vulnerability Assessment](https://img.shields.io/badge/Project-Vulnerability%20Assessment-blue)
![OpenVAS](https://img.shields.io/badge/Scanner-OpenVAS%20%2F%20Greenbone-green)
![Kali Linux](https://img.shields.io/badge/Platform-Kali%20Linux-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)

> **Basic Vulnerability Assessment Project using OpenVAS / Greenbone Community Edition**

A beginner-friendly cybersecurity project demonstrating the complete lifecycle of a basic vulnerability assessment: defining an authorized target, configuring a vulnerability scanner, performing a scan, reviewing vulnerabilities, prioritizing findings by severity, researching mitigations, and documenting the results.

---

# 📌 Table of Contents

* [Project Overview](#-project-overview)
* [Objective](#-objective)
* [Learning Outcomes](#-learning-outcomes)
* [What is Vulnerability Assessment?](#-what-is-vulnerability-assessment)
* [What is OpenVAS?](#-what-is-openvas)
* [Tools Used](#-tools-used)
* [Project Workflow](#-project-workflow)
* [Assessment Methodology](#-assessment-methodology)
* [Lab Environment](#-lab-environment)
* [Installation](#-installation)
* [OpenVAS Setup](#-openvas-setup)
* [Configure Scan Target](#-configure-scan-target)
* [Create Vulnerability Scan](#-create-vulnerability-scan)
* [Run the Scan](#-run-the-scan)
* [Review Scan Results](#-review-scan-results)
* [Vulnerability Findings](#-vulnerability-findings)
* [Risk Prioritization](#-risk-prioritization)
* [Remediation](#-remediation)
* [Verification](#-verification)
* [Screenshots](#-screenshots)
* [Interview Questions](#-interview-questions)
* [Challenges](#-challenges)
* [Limitations](#-limitations)
* [Future Improvements](#-future-improvements)
* [Project Structure](#-project-structure)
* [Security and Ethics](#-security-and-ethics)
* [Conclusion](#-conclusion)
* [Skills Demonstrated](#-skills-demonstrated)
* [Author](#-author)

---

# 📖 Project Overview

Vulnerability assessment is an important part of cybersecurity because it helps organizations identify weaknesses in systems before attackers can exploit them.

This project focuses on performing a **basic vulnerability assessment of an authorized local computer/lab machine** using **OpenVAS / Greenbone Community Edition**.

The assessment follows a standard workflow:

```text
Define Scope
     ↓
Identify Target
     ↓
Configure OpenVAS
     ↓
Create Scan Task
     ↓
Run Vulnerability Scan
     ↓
Review Findings
     ↓
Prioritize Risks
     ↓
Research Mitigations
     ↓
Apply Fixes
     ↓
Re-scan
     ↓
Document Results
```

The project provides introductory practical experience with vulnerability management and security assessment.

---

# 🎯 Objective

The main objective of this project is to gain practical experience in vulnerability assessment using a free vulnerability-scanning platform.

The project aims to:

* Install and configure OpenVAS.
* Configure an authorized local system as a scan target.
* Perform a vulnerability scan.
* Identify common security weaknesses.
* Understand vulnerability severity.
* Understand CVSS scores.
* Review evidence provided by the scanner.
* Research remediation techniques.
* Prioritize critical and high-risk vulnerabilities.
* Document findings.
* Capture screenshots of the assessment.
* Produce a vulnerability assessment report.
* Understand the importance of re-scanning after remediation.

---

# 🎓 Learning Outcomes

After completing this project, the following concepts are demonstrated:

### Cybersecurity

* Vulnerability assessment
* Vulnerability management
* Risk prioritization
* Security misconfiguration
* Patch management
* Attack surface
* Security hardening
* Risk remediation

### Vulnerability Management

* Scan target configuration
* Scan profiles
* Vulnerability severity
* CVSS
* False positives
* Evidence validation
* Remediation
* Verification scanning

### SOC / Blue Team

* Security monitoring mindset
* Identifying weaknesses
* Investigating security findings
* Prioritizing security risks
* Documenting security issues
* Communicating technical risks

---

# 🔎 What is Vulnerability Assessment?

A vulnerability assessment is a systematic process of identifying, analyzing, prioritizing, and documenting security weaknesses in systems.

A vulnerability may exist because of:

* Outdated software
* Missing security patches
* Weak configurations
* Unnecessary services
* Legacy protocols
* Insecure network services
* Information disclosure
* Weak security controls
* Incorrect access configurations

A vulnerability scanner automates many of the initial checks.

However:

> A vulnerability scan does not automatically prove that a system has been compromised.

Scanner results should be validated and interpreted within the context of the affected asset.

---

# 🛡️ What is OpenVAS?

**OpenVAS** is an open-source vulnerability scanner associated with the Greenbone vulnerability-management ecosystem.

It can perform automated security checks against authorized targets.

The scanner can identify issues related to:

* Network services
* Operating systems
* Software versions
* Known vulnerabilities
* Protocols
* Security configurations
* Encryption settings
* Information disclosure

The scanner produces findings that can be reviewed by severity and other attributes.

---

# 🧰 Tools Used

| Tool                                  | Purpose                             |
| ------------------------------------- | ----------------------------------- |
| OpenVAS / Greenbone Community Edition | Vulnerability scanning              |
| Kali Linux                            | Security testing/lab platform       |
| Linux                                 | Scanner/lab operating environment   |
| Web Browser                           | OpenVAS web interface               |
| CVSS                                  | Vulnerability severity assessment   |
| Python                                | Report/document generation          |
| ReportLab                             | PDF report generation               |
| Git                                   | Version control                     |
| GitHub                                | Project documentation and portfolio |

---

# 🔬 Project Workflow

The complete workflow used in this project is:

```text
                Vulnerability Assessment
                         │
                         ▼
                  Define Scope
                         │
                         ▼
                 Identify Target
                         │
                         ▼
                 Install OpenVAS
                         │
                         ▼
              Configure Scanner
                         │
                         ▼
                 Create Target
                         │
                         ▼
                  Create Task
                         │
                         ▼
                  Start Scan
                         │
                         ▼
                Wait for Scan
                         │
                         ▼
                Review Results
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
       Critical         High          Medium/Low
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                  Risk Prioritization
                         │
                         ▼
                    Remediation
                         │
                         ▼
                     Re-scan
                         │
                         ▼
                    Final Report
```

---

# 🧪 Assessment Methodology

The assessment follows these phases.

## Phase 1 — Planning

Determine:

* What system will be scanned?
* Who owns the system?
* What IP address should be scanned?
* What services are in scope?
* What scan configuration should be used?

Only authorized systems should be scanned.

---

## Phase 2 — Scanner Preparation

OpenVAS is installed and configured.

The scanner requires vulnerability-feed information so that it can perform current security checks.

The exact installation procedure depends on the OpenVAS/Greenbone distribution and version being used.

---

## Phase 3 — Target Configuration

The target system is added to OpenVAS.

For a real local lab:

```text
192.168.x.x
```

or an appropriate localhost configuration may be used where supported.

### Demonstration Target

For the documentation package associated with this project, the following address is used:

```text
192.0.2.25
```

This is a **documentation/test address** and is not intended to represent a real scanned machine.

---

# 🖥️ Lab Environment

A typical real implementation can use:

```text
┌───────────────────────┐
│       Kali Linux      │
│                       │
│ OpenVAS / Greenbone   │
│ Vulnerability Scanner │
└───────────┬───────────┘
            │
            │ Authorized Scan
            ▼
┌───────────────────────┐
│     Local PC / VM     │
│                       │
│ Authorized Target     │
└───────────────────────┘
```

For learning, an isolated virtual machine is recommended.

---

# ⚙️ Installation

## Prerequisites

Recommended:

```text
Kali Linux / Ubuntu
2+ CPU cores
4+ GB RAM
Adequate disk space
Internet access for feed updates
```

The scanner can require significant resources depending on the scan configuration and target.

---

# 🐧 Installing OpenVAS on Kali Linux

On a current Kali installation, use the OpenVAS/Greenbone packages available for your Kali release.

First update package information:

```bash
sudo apt update
```

Install the OpenVAS package available for your environment:

```bash
sudo apt install gvm
```

Then run the initial setup:

```bash
sudo gvm-setup
```

Check the installation:

```bash
sudo gvm-check-setup
```

Start the services:

```bash
sudo gvm-start
```

The exact commands may vary between Kali releases, so always follow the documentation/package instructions applicable to the version installed on your machine.

---

# 🌐 Accessing the Web Interface

After starting Greenbone/OpenVAS, access the web interface using the address displayed by the startup process.

A typical local deployment uses:

```text
https://127.0.0.1:9392
```

The browser may display a certificate warning for a locally generated certificate.

For a local lab, verify that the address is actually your local OpenVAS interface before proceeding.

---

# 🎯 Configure Scan Target

Create a new target in the OpenVAS interface.

Example:

```text
Name:
Local PC Baseline Scan

Host:
192.168.1.100

Port List:
All IANA TCP

Scanner:
OpenVAS Default Scanner
```

For this repository's simulated evidence:

```text
Target:
192.0.2.25
```

Again, this is **illustrative documentation data only**.

---

# 📝 Create a Scan Task

Create a new scan task.

Example:

```text
Task Name:
Local PC Baseline Scan

Target:
Local PC

Scan Configuration:
Full and Fast

Scanner:
OpenVAS Default Scanner
```

A full scan can take:

```text
30–60 minutes
```

or considerably longer depending on:

* Target size
* Number of services
* Network conditions
* Scanner resources
* Scan configuration
* Vulnerability feed size

---

# ▶️ Run the Scan

Start the scan task.

The scanner will perform security checks against the configured target.

The workflow is:

```text
Target
  ↓
Port/service discovery
  ↓
Service identification
  ↓
Vulnerability checks
  ↓
Evidence collection
  ↓
Risk classification
  ↓
Results
```

The scan should be allowed to complete before analyzing the final results.

---

# 📊 Review Scan Results

After completion, review:

* Total vulnerabilities
* Severity
* CVSS score
* Affected host
* Affected service
* Detection confidence
* Evidence
* Recommended solution
* References

Example severity categories:

```text
Critical
High
Medium
Low
Log / Informational
```

---

# 📋 Simulated Scan Configuration

The project documentation uses the following illustrative configuration:

| Parameter      | Value                   |
| -------------- | ----------------------- |
| Target         | 192.0.2.25              |
| Scanner        | OpenVAS Default Scanner |
| Scan Profile   | Full and Fast           |
| Status         | Completed               |
| Duration       | 42 minutes              |
| Total Findings | 7                       |
| Critical       | 0                       |
| High           | 2                       |
| Medium         | 3                       |
| Low            | 2                       |

> **These values are simulated for documentation purposes and are not a real scan result.**

---

# 🚨 Simulated Vulnerability Findings

The following findings are included as **illustrative training data** to demonstrate how a vulnerability assessment report can be structured.

| Severity | Finding                         | CVSS | Recommended Action                             |
| -------- | ------------------------------- | ---: | ---------------------------------------------- |
| HIGH     | TLS 1.0 / weak protocol support |  7.4 | Disable legacy TLS and prefer modern protocols |
| HIGH     | SMB signing not required        |  7.1 | Require SMB signing where appropriate          |
| MEDIUM   | Outdated OpenSSH package        |  5.3 | Update the package                             |
| MEDIUM   | Missing security headers        |  5.0 | Configure appropriate security headers         |
| MEDIUM   | ICMP timestamp response enabled |  4.3 | Disable if unnecessary                         |
| LOW      | Service information disclosure  |  3.1 | Reduce unnecessary information exposure        |
| LOW      | Verbose SSH banner              |  2.6 | Minimize unnecessary banner information        |

These examples demonstrate the type of findings that can be documented.

They should **not** be interpreted as findings on an actual computer.

---

# 🔴 Finding 1 — Legacy TLS Support

### Severity

```text
HIGH
```

### Simulated CVSS

```text
7.4
```

### Issue

A service may support an older TLS protocol such as TLS 1.0.

Legacy cryptographic protocols can provide weaker security than current protocol versions.

### Risk

An organization may have reduced transport-security protection when legacy protocols are allowed.

### Recommended Mitigation

Disable unnecessary legacy TLS versions.

Prefer:

```text
TLS 1.2
TLS 1.3
```

where supported.

### Verification

After making the configuration change:

```text
Reconfigure service
       ↓
Restart service if required
       ↓
Run vulnerability scan again
       ↓
Verify finding is resolved
```

---

# 🔴 Finding 2 — SMB Signing Not Required

### Severity

```text
HIGH
```

### Simulated CVSS

```text
7.1
```

### Issue

SMB signing is not required in the simulated finding.

### Risk

Depending on the environment and other controls, lack of required SMB signing can increase exposure to certain network-level credential relay or tampering scenarios.

### Recommended Mitigation

Enable or require SMB signing according to the operating system and organizational security baseline.

### Verification

Perform a follow-up vulnerability scan and verify the finding is no longer reported.

---

# 🟠 Finding 3 — Outdated OpenSSH

### Severity

```text
MEDIUM
```

### Issue

The simulated scanner identifies an outdated OpenSSH package.

### Risk

Older software versions can contain known security vulnerabilities.

### Recommended Mitigation

Update the operating system packages using trusted vendor repositories.

Example:

```bash
sudo apt update
sudo apt upgrade
```

Then verify the installed version and restart affected services if required.

A production change should follow the organization's patch-management process.

---

# 🟠 Finding 4 — Missing Security Headers

### Severity

```text
MEDIUM
```

### Issue

A local web service may not provide recommended browser security headers.

Examples include:

```text
Content-Security-Policy
X-Content-Type-Options
Referrer-Policy
Frame protection
```

### Mitigation

Configure security headers according to application requirements.

The exact configuration depends on the web server and application.

---

# 🟠 Finding 5 — ICMP Timestamp Response

### Severity

```text
MEDIUM
```

### Issue

A system may respond to ICMP timestamp requests.

### Risk

This can disclose system timing information.

### Mitigation

Disable the behavior if it is unnecessary and if doing so is consistent with network requirements.

---

# 🟢 Finding 6 — Service Information Disclosure

### Severity

```text
LOW
```

### Issue

A service may expose unnecessary implementation or version information.

### Mitigation

Minimize unnecessary service banners and metadata where practical.

---

# 🟢 Finding 7 — Verbose SSH Banner

### Severity

```text
LOW
```

### Issue

An SSH service may expose unnecessary information in its banner.

### Mitigation

Use a minimal banner and avoid unnecessarily exposing implementation details.

---

# 📈 Risk Prioritization

Vulnerabilities should not be prioritized solely by CVSS.

A security analyst should also consider:

```text
CVSS
+
Asset importance
+
Internet exposure
+
Exploitability
+
Business impact
+
Existing security controls
```

Example:

```text
High CVSS
     +
Internet-facing server
     +
Known exploitation
     =
Very high priority
```

A medium-severity vulnerability on a critical internet-facing server may deserve higher operational priority than a high-severity issue on an isolated test machine.

---

# 🔧 Remediation Process

The recommended remediation lifecycle is:

```text
Identify
   ↓
Validate
   ↓
Prioritize
   ↓
Plan
   ↓
Remediate
   ↓
Verify
   ↓
Document
```

---

# 🔄 Verification / Re-Scan

After fixing vulnerabilities, perform another scan.

The goal is to determine whether:

```text
Previous Scan
     ↓
7 Findings
     ↓
Remediation
     ↓
Second Scan
     ↓
Reduced Findings
```

For example:

```text
Before remediation:

HIGH      2
MEDIUM    3
LOW       2
----------------
TOTAL     7
```

After remediation, the analyst should compare the new scan results.

The actual numbers must come from the real follow-up scan.

---

# 📸 Screenshots

The repository should contain evidence of the assessment.

Recommended screenshots:

```text
screenshots/
│
├── 01_openvas_dashboard.png
├── 02_scan_target.png
├── 03_scan_task.png
├── 04_scan_results.png
├── 05_vulnerability_detail.png
├── 06_remediation.png
└── 07_final_report.png
```

### Screenshot 1 — OpenVAS Dashboard

Shows:

* Scanner interface
* Scan status
* Target
* Findings

![OpenVAS Dashboard](screenshots/01_openvas_dashboard_simulated.png)

> This repository currently contains an illustrative screenshot.

---

### Screenshot 2 — Target Configuration

Shows:

```text
Target
IP address
Port configuration
Scanner
```

![Target Configuration](screenshots/02_scan_target_simulated.png)

---

### Screenshot 3 — Scan Results

Shows the vulnerability result list.

![Scan Results](screenshots/03_scan_results_simulated.png)

---

### Screenshot 4 — Vulnerability Details

Shows an example of a high-severity finding.

![Vulnerability Details](screenshots/04_vulnerability_detail_simulated.png)

---

### Screenshot 5 — Assessment Report

Shows the final report summary.

![Assessment Report](screenshots/05_report_simulated.png)

---

# 📑 Project Report

A formal PDF report is included with this project.

```text
Basic_Vulnerability_Scan_OpenVAS_Project_Report.pdf
```

The report covers:

* Introduction
* Objective
* Tools
* Methodology
* OpenVAS workflow
* Scan configuration
* Simulated findings
* Severity
* CVSS
* Mitigation
* Interview questions
* Conclusion
* Ethical considerations

---

# 💬 Interview Questions

## 1. What is vulnerability scanning?

Vulnerability scanning is the automated process of identifying known vulnerabilities, insecure configurations, outdated software, exposed services, and other weaknesses in authorized systems.

---

## 2. What is OpenVAS?

OpenVAS is an open-source vulnerability scanner used as part of the Greenbone vulnerability-management ecosystem.

---

## 3. What is CVSS?

CVSS stands for:

```text
Common Vulnerability Scoring System
```

It provides a standardized method for describing vulnerability severity.

---

## 4. Does a vulnerability scan prove that a system has been compromised?

No.

A vulnerability scan identifies potential weaknesses.

Compromise requires additional evidence such as:

* Security logs
* EDR alerts
* Authentication events
* Process activity
* Network telemetry
* File-system evidence

---

## 5. Why can vulnerability scans take a long time?

Because the scanner performs many checks across:

* Ports
* Services
* Software
* Protocols
* Configurations
* Known vulnerabilities

The duration depends on the target and scan configuration.

---

## 6. What should you do after finding a critical vulnerability?

A good workflow is:

```text
Validate
   ↓
Understand impact
   ↓
Prioritize
   ↓
Apply mitigation
   ↓
Verify
   ↓
Re-scan
   ↓
Document
```

---

## 7. What is a false positive?

A false positive occurs when a scanner reports a potential vulnerability that is not actually applicable or exploitable in the specific environment.

Findings should be validated before major changes are made.

---

## 8. Why is patch management important?

Security vulnerabilities are frequently discovered in operating systems and applications.

Applying vendor security updates reduces exposure to known vulnerabilities.

---

## 9. What is the difference between vulnerability and threat?

### Vulnerability

A weakness that can potentially be exploited.

### Threat

Something capable of causing harm by exploiting a weakness.

### Risk

The potential impact resulting from a threat exploiting a vulnerability.

---

# 🧩 Vulnerability Management Lifecycle

```text
        Asset Discovery
              ↓
        Vulnerability Scan
              ↓
        Vulnerability
        Identification
              ↓
          Validation
              ↓
        Risk Prioritization
              ↓
          Remediation
              ↓
         Verification
              ↓
          Reporting
              ↓
        Continuous Cycle
```

---

# 🧠 Skills Demonstrated

This project demonstrates introductory practical skills in:

### Vulnerability Assessment

* Vulnerability scanning
* Scan configuration
* Target configuration
* Vulnerability classification
* CVSS interpretation
* Risk prioritization

### Linux

* Kali Linux
* Package management
* Services
* Networking
* System administration

### Cybersecurity

* Security hardening
* Patch management
* Attack-surface awareness
* Security configuration
* Vulnerability management

### SOC / Blue Team

* Finding analysis
* Risk prioritization
* Security documentation
* Remediation tracking
* Verification

### Documentation

* Technical reporting
* Evidence collection
* Screenshot documentation
* Executive summaries
* Remediation recommendations

---

# ⚠️ Limitations

This is an introductory vulnerability assessment project.

Limitations include:

* Scanner results require validation.
* CVSS does not represent complete business risk.
* A vulnerability scanner cannot prove compromise.
* Network conditions can affect scan results.
* Some vulnerabilities require authenticated scanning for better visibility.
* Results can include false positives.
* Scan configurations affect findings.
* A single scan represents only a point in time.

---

# 🚀 Future Improvements

Future versions could include:

## 1. Authenticated Scanning

Configure authorized credentials to improve visibility into:

* Installed packages
* Patch levels
* Local configurations
* Operating-system vulnerabilities

---

## 2. Automated Remediation Tracking

Create a dashboard showing:

```text
Open
In Progress
Remediated
Verified
Accepted Risk
```

---

## 3. Multiple Targets

Support:

```text
PC
Server
VM
Web Server
Database Server
Network Device
```

---

## 4. Vulnerability Trend Analysis

Track:

```text
Month 1 → 25 vulnerabilities
Month 2 → 17 vulnerabilities
Month 3 → 9 vulnerabilities
```

This can demonstrate whether the organization's security posture is improving.

---

## 5. CVE Integration

Add additional CVE information including:

```text
CVE ID
CVSS
Affected Software
Vendor
Published Date
References
```

---

## 6. SIEM Integration

Future versions could integrate vulnerability findings with:

```text
Wazuh
Splunk
Elastic
OpenSearch
```

---

## 7. Automated Reporting

Generate:

```text
Executive Report
Technical Report
Remediation Report
Risk Dashboard
```

---

# 📁 Project Structure

Recommended repository structure:

```text
basic-vulnerability-assessment/
│
├── README.md
│
├── reports/
│   └── vulnerability-assessment-report.pdf
│
├── screenshots/
│   ├── 01_openvas_dashboard.png
│   ├── 02_scan_target.png
│   ├── 03_scan_task.png
│   ├── 04_scan_results.png
│   ├── 05_vulnerability_detail.png
│   ├── 06_remediation.png
│   └── 07_final_report.png
│
├── evidence/
│   └── sanitized-results/
│
└── docs/
    ├── methodology.md
    └── remediation.md
```

---

# 🔐 Security and Ethics

This project must only be performed against systems that you own or are explicitly authorized to assess.

Do not scan:

* Random public IP addresses
* Company systems without authorization
* University infrastructure without permission
* Third-party servers
* Production systems outside the defined scope

Vulnerability scanners can generate substantial network traffic and may affect services.

Always define:

```text
Scope
Authorization
Target
Time Window
Scan Type
Testing Limitations
```

before performing an assessment.

---

# 🚫 Sensitive Information

Never upload the following to a public GitHub repository:

```text
Passwords
API keys
SSH private keys
Authentication tokens
Real customer information
Confidential IP addresses
Internal hostnames
Production logs
Security credentials
Private vulnerability reports
```

Use sanitized or synthetic data for public demonstrations.

---

# ⚠️ Important Note About This Repository's Demonstration Evidence

The screenshots and scan findings included with the initial project package are **simulated/illustrative training evidence**.

The demonstration uses:

```text
192.0.2.25
```

as a documentation/test address.

It does **not** represent a real computer that was scanned.

If this repository is used as evidence of an actual vulnerability assessment, replace the simulated screenshots and findings with screenshots and results obtained from your own authorized OpenVAS scan.

---

# 📊 Example Security Assessment Summary

```text
===============================================
       VULNERABILITY ASSESSMENT SUMMARY
===============================================

Target:
192.0.2.25

Scan:
Local PC Baseline Scan

Status:
Completed

Total Findings:
7

Critical:
0

High:
2

Medium:
3

Low:
2

Overall Simulated Risk:
MODERATE

Priority:
Remediate high-severity findings first.
===============================================
```

---

# 🏆 Project Outcome

This project provides introductory practical experience with vulnerability assessment and demonstrates how security professionals can use automated scanners to identify weaknesses in an authorized system.

The project covers the complete basic assessment lifecycle:

```text
Planning
   ↓
Scanning
   ↓
Identification
   ↓
Analysis
   ↓
Risk Prioritization
   ↓
Remediation
   ↓
Verification
   ↓
Reporting
```

It also demonstrates the importance of:

* Patch management
* Secure configuration
* Risk-based prioritization
* Evidence validation
* Re-scanning
* Security documentation

---

# 📜 Conclusion

The Basic Vulnerability Assessment project demonstrates the practical use of OpenVAS/Greenbone Community Edition for identifying common security weaknesses in an authorized system.

The assessment process begins with defining scope and configuring the target, followed by running a vulnerability scan and analyzing the resulting findings. Vulnerabilities are then prioritized according to severity, CVSS, asset importance, exposure, and potential impact.

The project also demonstrates that vulnerability scanning is only one part of vulnerability management. Findings should be validated, remediated, and verified through follow-up scanning.

This project provides a strong foundation for further learning in:

```text
Vulnerability Management
        +
SOC Operations
        +
Blue Team Security
        +
Security Hardening
        +
Incident Response
```

---

# 🔗 Related Cybersecurity Projects

This project can be combined with other defensive-security projects such as:

* Log File Analyzer for Intrusion Detection
* Wazuh SIEM Lab
* Splunk SOC Investigation Lab
* Linux SSH Brute-Force Detection
* Web Security Assessment
* Security Monitoring Dashboard
* Threat Hunting Lab

Together, these projects demonstrate a broader SOC Analyst skill set.

---

# 👨‍💻 Author

**Vipin Kumar**

Cybersecurity / SOC Analyst Portfolio

Areas of interest:

```text
SOC Operations
Cybersecurity
Threat Detection
Vulnerability Management
SIEM
Incident Response
Blue Team Security
Log Analysis
```

---

# ⭐ If You Found This Project Useful

If this project helped you understand vulnerability assessment, consider giving the repository a ⭐ on GitHub.

---

# ⚖️ Disclaimer

This project is intended for:

* Educational purposes
* Cybersecurity training
* Authorized vulnerability assessment
* Personal lab environments
* Defensive security research

Always obtain explicit authorization before scanning a system or network.

**Never perform vulnerability scans against systems that you do not own or have permission to assess.**
