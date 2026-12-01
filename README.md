
# Mediroza General Hospital – Week 4 Penetration Testing Project

**Programme:** NetworkWalks Cybersecurity and Ethical Hacking Internship  
**Batch:** B084  
**Project:** Week 4 – Full Black-Box Penetration Testing  
**Date:** November 2026

## Project Overview

This project documents an educational penetration-testing exercise involving the Mediroza General Hospital web application.

The assessment focused on identifying security weaknesses in a web application, evaluating document security, reviewing exposed resources, and documenting vulnerabilities with appropriate remediation recommendations.

The project provided practical experience in reconnaissance, authentication testing, vulnerability assessment, evidence collection, and security reporting.

> **Disclaimer:** This repository documents an educational exercise. Testing must only be performed on systems for which explicit authorisation has been granted.

## Objectives

- Identify publicly exposed information and application entry points.
- Assess authentication mechanisms and identify security weaknesses.
- Examine the security of password-protected PDF documents.
- Review document metadata for sensitive information.
- Identify exposed directories and backup files.
- Document vulnerabilities and recommend appropriate remediation.

## Tools Used

- Burp Suite
- Nmap
- WhatWeb
- cURL
- WAFW00F
- DNSRecon
- WHOIS
- NSLookup
- qpdf
- pdfinfo
- ExifTool

## Project Methodology

### M1 – Initial Access and Web Application Assessment

Activities included:

- Reviewing publicly accessible information, including robots.txt.
- Identifying application directories and login entry points.
- Assessing authentication behaviour.
- Identifying username enumeration indicators.
- Documenting SQL injection and authentication-bypass weaknesses.
- Identifying three PDF reports.

### M2 – PDF Document Security Assessment

Activities included:

- Examining password protection applied to PDF documents.
- Assessing weak document-password protection.
- Reviewing document security using local tools.
- Documenting the risks associated with weak PDF passwords.

### M3 – Metadata and Backup Exposure

Activities included:

- Reviewing PDF metadata using ExifTool.
- Identifying potentially sensitive information in document metadata.
- Discovering an exposed legacy backup directory.
- Assessing the risk of an accessible database backup containing staff and shareholder information.

### M4 – Vulnerability Findings and Recommendations

The assessment documented seven findings:

| ID | Vulnerability | Severity |
|---|---|---|
| F-01 | Username Enumeration | Medium |
| F-02 | SQL Injection Authentication Bypass | Critical |
| F-03 | Sensitive PDF Reports Accessible After Authentication Bypass | High |
| F-04 | Weak PDF Passwords | High |
| F-05 | Sensitive Information in PDF Metadata | Medium |
| F-06 | Exposed Backup Directory and Directory Listing | Critical |
| F-07 | Sensitive Information in Exposed Database Backup | Critical |


## Key Learning Outcomes

Through this project, I strengthened my understanding of:

- Web application penetration testing.
- Authentication and access-control weaknesses.
- SQL injection risks.
- PDF document security.
- Metadata analysis.
- Sensitive information exposure.
- Vulnerability documentation and remediation.
- Professional penetration-testing reporting.

## Recommendations

1. Implement parameterised SQL queries.
2. Use consistent authentication error messages.
3. Implement appropriate rate limiting and account protection.
4. Enforce server-side authorisation for sensitive documents.
5. Use strong document protection and access controls.
6. Remove unnecessary metadata before sharing documents.
7. Disable directory listing.
8. Store database backups outside publicly accessible web directories.
9. Encrypt backups and restrict access.
10. Review server logs and investigate potential unauthorised access.

## Author

**Name:** Elizabeth Ogijoh 
**Programme:** NetworkWalks Cybersecurity and Ethical Hacking Internship  
**Batch:** B084  
**Project:** Week 4 Penetration Testing

## Acknowledgement

Special thanks to NetworkWalks and my instructor, Waqas Karim, for the practical learning experience and guidance throughout the internship.

---

**Disclaimer:** This project is for educational and portfolio purposes. Sensitive personal information, credentials, confidential documents, and raw database records are intentionally excluded.

