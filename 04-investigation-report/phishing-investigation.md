# Phishing Investigation Report

## Alert
Phishing Email Detection

## Alert Trigger
SPF authentication failure detected in email logs.

## Observed Email
- Sender: ceo@company-support.com
- Recipient: finance@company.com
- Subject: Confidential Payment Request

## Investigation Findings
- Sender domain closely resembled a legitimate executive domain.
- Email targeted the finance department.
- SPF validation failed.
- DMARC validation failed.
- Subject contained a payment-related request commonly associated with Business Email Compromise (BEC).

## Impact Assessment
Potential financial fraud attempt through executive impersonation.

## Severity
High

## Conclusion
The email was identified as a phishing attempt involving CEO impersonation. Multiple indicators including domain spoofing, SPF failure, DMARC failure, and a finance-related payment request suggest a Business Email Compromise (BEC) attack.
