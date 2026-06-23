# 📧 Splunk Phishing Analysis & Detection Lab

## 📌 Project Overview

This project demonstrates phishing email analysis and detection using Splunk Enterprise. A simulated email security dataset was ingested into a dedicated Splunk index and analyzed using SPL queries to identify phishing indicators such as authentication failures, suspicious attachments, and executive impersonation attempts.

The project focuses on log ingestion, phishing investigation, dashboard creation, and alert generation from a SOC Analyst perspective.

---

## 🎯 Objectives

- Ingest email security logs into Splunk.
- Analyze phishing indicators using SPL.
- Investigate SPF, DKIM, and DMARC failures.
- Identify suspicious attachments and sender domains.
- Detect Business Email Compromise (BEC) attempts.
- Create dashboards for phishing visibility.
- Configure real-time phishing alerts.

---

## 🛠 Technologies Used

- Splunk Enterprise 10.4
- Search Processing Language (SPL)
- Email Security Analysis
- Dashboarding
- Alerting
- Threat Investigation

---

## 🏗 Architecture

```text
Email Security Logs
        ↓
   Splunk Index
        ↓
    SPL Queries
        ↓
 Investigation
        ↓
   Dashboard
        ↓
      Alert
```

---

## 📂 Project Structure

```text
splunk-phishing-analysis-lab
│
├── 01-dataset
│   └── phishing_logs.csv
│
├── 02-spl-queries
│   └── phishing_queries.md
│
├── 03-screenshots
│
├── 04-investigation-report
│   └── phishing-investigation.md
│
└── README.md
```

---

## 🔍 Investigation Scenarios

### SPF Failure Analysis

Identified emails that failed Sender Policy Framework (SPF) validation to detect potential sender spoofing attempts.

### DMARC Failure Analysis

Investigated emails failing DMARC authentication checks to identify suspicious email activity.

### Suspicious Attachment Analysis

Reviewed potentially malicious attachments including ZIP and HTML files commonly used in phishing campaigns.

### CEO Impersonation Analysis

Detected Business Email Compromise (BEC) attempts through executive impersonation and look-alike domains.

---

## 📊 Dashboard Components

- Authentication Results
- Top Senders
- Attachment Analysis
- Phishing Activity Overview

---

## 🚨 Alert Configuration

### Alert Name

**Phishing Email Detection**

### Detection Query

```spl
index=phishing spf_status=Fail
```

Alert configured to identify potentially malicious emails containing authentication failures.

---

## 📖 Key Findings

- Multiple emails failed SPF and DMARC validation.
- Suspicious ZIP and HTML attachments were identified.
- Executive impersonation activity was detected.
- Potential Business Email Compromise (BEC) indicators were observed.

---

## 📷 Screenshots

Screenshots of data ingestion, phishing investigations, dashboards, and alert configuration are available in the `03-screenshots` directory.

---

## 👨‍💻 Author

**Soham Sidral**
