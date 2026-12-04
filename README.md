# Week 4 – Web Application Penetration Testing

## Project Overview

This project was completed as part of the NetworkWALKS Cybersecurity Internship programme.

The objective was to identify, assess and document security vulnerabilities within a hospital web application in a controlled training environment.

## Tools Used

- Kali Linux
- Firefox Web Browser
- NetworkWALKS Hash Calculator
- NetworkWALKS Password Cracker
- John the Ripper (JTR) Extended Wordlist
- ExifTool
- ChatGPT

## Milestone 1 – Web Application Exploitation

- Web reconnaissance and directory discovery.
- Username enumeration.
- Identification of database error disclosure.
- SQL injection and successful authentication bypass.
- Retrieval of three password-protected PDF documents.

## Milestone 2 – Password Cracking and PDF Decryption

- Extraction and analysis of PDF hash values.
- Dictionary-based password recovery.
- Password recovery using the JTR Extended Wordlist.
- Successful recovery of passwords for all three PDF documents.
- PDF decryption and assessment of document confidentiality.

## Milestone 3 – Metadata Analysis and Information Disclosure

- Metadata extraction using ExifTool on Kali Linux.
- Investigation of legacy web resources.
- Discovery of an exposed SQL database backup.
- Analysis of confidential employee and shareholder records.
- Assessment of information disclosure risks.

## Summary of Findings

| Vulnerability | Risk Rating |
|---|---|
| SQL Injection Authentication Bypass | Critical |
| Username Enumeration | Medium |
| Database Error Information Disclosure | Medium |
| Weak PDF Password Protection | High |
| Confidential Database Backup Exposure | High |

**Overall Assessed Risk: Critical**

## Recommendations

- Implement parameterised SQL queries.
- Strengthen authentication and access controls.
- Implement secure application error handling.
- Enforce strong passwords and modern encryption.
- Remove exposed database backups.
- Secure or decommission legacy web resources.
- Conduct periodic vulnerability assessments and penetration testing.

## Skills Demonstrated

- Web Application Penetration Testing
- Ethical Hacking
- Vulnerability Identification and Assessment
- Password Security Testing
- Metadata Analysis
- Security Risk Assessment
- Technical Evidence Documentation
- Penetration Testing Report Writing
- Remediation Planning

## Project Deliverable

A comprehensive penetration testing report covering:

1. Executive Summary
2. Scope and Methodology
3. Findings and Proof of Exploitation
4. Risk Rating and Justification
5. Recommendations and Remediation
6. ### Penetration Testing Report

[View the Full Penetration Testing Report (PDF)](./Week_04_Penetration_Testing_Public_Report.pdf)

## Key Learning Outcome

This assignment demonstrated how multiple security weaknesses can be chained together to compromise sensitive information.

It reinforced the importance of defence in depth, secure application development, effective access controls and responsible information management.

## Ethical Disclaimer

This project was undertaken for educational purposes as part of a cybersecurity training assignment.

Confidential information, recovered passwords, hash values and personal records have been excluded from this public documentation.

## Acknowledgements

Special thanks to **NetworkWALKS** and **Waqas Karim** for the practical training, guidance and opportunity to develop hands-on cybersecurity skills.

---

**Programme:** NetworkWALKS Cybersecurity Internship  
**Week:** 4  
**Project:** Web Application Penetration Testing  
**Status:** Completed
