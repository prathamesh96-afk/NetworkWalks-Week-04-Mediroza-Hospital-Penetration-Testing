# NetworkWalks B084B – Week 04
# Mediroza General Hospital – Penetration Testing

**Program:** NetworkWalks Cybersecurity Program  
**Batch:** B084B  
**Author:** Prathamesh Kisan Satre  
**Target:** Mediroza Hospital  
**Assessment Type:** Black-Box Penetration Testing  
**Environment:** Kali Linux  

---

## 1. Project Overview

This repository documents my Week 04 practical project as part of the NetworkWalks Cybersecurity Program.

The project focuses on identifying and understanding web application security vulnerabilities through the Mediroza General Hospital assessment.

During this practical, I explored SQL injection, patient portal security, PDF encryption, password auditing, hash calculation and directory listing.

The assessment is organized into three technical milestones followed by the final penetration-testing report.

## 2. Project Objectives

- Understand black-box penetration-testing methodology.
- Study SQL injection vulnerabilities.
- Understand authentication and access-control weaknesses.
- Assess PDF document security.
- Learn hash calculation and password auditing.
- Understand directory listing and information disclosure.
- Identify security risks and their potential impact.
- Prepare vulnerability documentation and remediation recommendations.

---

# 3. Milestone 1 – Initial Access

## SQL Injection and Patient Portal Security

### Activities Performed

During the initial assessment, I examined the hospital web application's input handling and authentication behaviour.

The practical involved studying SQL injection and identifying weaknesses in authentication mechanisms.

The assessment demonstrated the security implications of improper input handling and access-control weaknesses.

### Security Risks

| Vulnerability | Potential Impact | Severity |
|---|---|---|
| SQL Injection | Unauthorized application access and potential database compromise | Critical |
| Authentication Weakness | Unauthorized access to restricted functionality | High |
| Improper Access Control | Access to resources beyond assigned permissions | High |

### Screenshots and Evidence

#### 1. Patient Records

![Patient Records](Screenshots/pateint%20records.png)

### Security Observation

SQL injection can occur when an application handles user input insecurely.

It can potentially affect authentication mechanisms and expose sensitive application information.

**Recommendation:**
- Use parameterized SQL queries.
- Implement server-side input validation.
- Apply least-privilege database permissions.
- Avoid exposing database error messages.
- Implement proper authentication and authorization controls.

---

# 4. Milestone 2 – Data Extraction and PDF Security

## Patient Reports, Hash Calculation and Password Auditing

### Activities Performed

The second milestone focused on assessing the security of three PDF patient-report documents.

I explored PDF encryption, hash calculation and password auditing using John the Ripper (JTR).

The practical helped me understand document protection mechanisms and the importance of strong password security.

### Topics Covered

- PDF encryption and password protection.
- Hash extraction concepts.
- Hash calculation.
- Password auditing using John the Ripper.
- Password strength.
- Document confidentiality.

### Tools Used

- John the Ripper (JTR)
- Hash Calculator
- Kali Linux
- PDF Security Utilities

### Screenshots and Evidence

#### 1. Patient Report 1

![Patient Report 1](Screenshots/Patient_report1.png)

#### 2. Patient Report 2

![Patient Report 2](Screenshots/Patient_report2.png)

#### 3. Patient Report 3

![Patient Report 3](Screenshots/patient_report3.png)

#### 4. Hash Calculator

![Hash Calculator](Screenshots/Hash%20Calculator.png)

#### 5. Password Crack – John the Ripper

![Password Crack](Screenshots/Password_crack1.png)

### Security Risks

| Vulnerability | Potential Impact | Severity |
|---|---|---|
| Weak PDF Password | Unauthorized document access | High |
| Weak Encryption Configuration | Reduced document confidentiality | High |
| Weak Password Selection | Increased risk of password compromise | High |
| Inadequate Document Protection | Exposure of sensitive information | High |

### Security Observation

Sensitive PDF documents require appropriate encryption and strong password protection.

Organizations should ensure that confidential documents are stored securely and accessible only to authorized users.

**Recommendation:**
- Use strong encryption configurations.
- Apply strong document passwords.
- Restrict access to confidential PDFs.
- Review document-sharing permissions.
- Avoid storing sensitive reports in public directories.

---

# 5. Milestone 3 – Information Exposure

## Directory Listing and Sensitive Information Disclosure

### Activities Performed

The third milestone focused on identifying information exposure risks within the assessment environment.

During the practical, I observed an active directory listing associated with the `/old` directory.

An active directory listing can expose files and directory structures that should not be publicly accessible.

### Topics Covered

- Directory listing configuration.
- Publicly accessible directories.
- Information disclosure.
- File and directory exposure.
- Metadata and information-security risks.
- Legacy directory security.

### Screenshot and Evidence

#### 1. Directory Listing – Index of /old

![Directory Listing](Screenshots/listing%20directory.png)

### Security Risks

| Vulnerability | Potential Impact | Severity |
|---|---|---|
| Active Directory Listing | Disclosure of internal file structure | Medium |
| Exposed Sensitive Files | Unauthorized access to confidential information | Critical |
| Legacy Directory Exposure | Disclosure of outdated application resources | High |
| Metadata Disclosure | Exposure of internal organizational information | Medium |
| Improper File Permissions | Unauthorized access to restricted resources | High |

### Security Observation

Directory indexing should be disabled where unnecessary.

Sensitive files, backups and legacy resources should not be publicly accessible.

**Recommendation:**
- Disable unnecessary directory indexing.
- Restrict access to legacy directories.
- Remove unnecessary public files.
- Apply appropriate server-side permissions.
- Review publicly accessible resources regularly.

---

# 6. Overall Risk Assessment

The following table summarizes the potential risks examined during the practical.

| Vulnerability | Risk Level |
|---|---|
| SQL Injection | Critical |
| Authentication Weakness | High |
| Improper Access Control | High |
| Patient Report Exposure | Critical |
| Weak PDF Password Protection | High |
| Weak Encryption Configuration | High |
| Directory Listing | Medium |
| Legacy Directory Exposure | High |
| Metadata Disclosure | Medium |

**Note:** Severity ratings are preliminary and should be finalized based on verified evidence and the approved assessment scope.

---

# 7. Learning Outcomes

Through this Week 04 practical, I gained exposure to:

- Black-box penetration testing.
- SQL injection and web application security.
- Authentication and access-control weaknesses.
- Patient portal security.
- PDF encryption and password auditing.
- Hash calculation and hash analysis.
- John the Ripper.
- Directory listing and information disclosure.
- Security risk classification.
- Vulnerability remediation.
- Professional penetration-testing documentation.

---

# 8. Repository Structure

```text
NetworkWalks-Week-04-Mediroza-Hospital-Penetration-Testing/
│
├── README.md
│
├── Screenshots/
│   ├── pateint records.png
│   ├── Patient_report1.png
│   ├── Patient_report2.png
│   ├── patient_report3.png
│   ├── Hash_Calculator.png
│   ├── Password_crack1.png
│   └── listing directory.png
│
└── Report/
    └── Mediroza-Penetration-Testing-Report.pdf
```

---

# 9. Disclaimer

This repository documents educational cybersecurity assessment activities conducted as part of the NetworkWalks Cybersecurity Program.

All testing must remain within the written authorization and approved assessment scope.

Confidential patient records, employee information, passwords, private database contents and sensitive documents must not be published or distributed.

All screenshots and supporting evidence should be appropriately redacted before public sharing.

---

# 10. Acknowledgement

Thanks to **NetworkWalks** and **Waqas Karim (CCIE)** for their guidance and the opportunity to gain practical exposure to web application security and penetration testing.

---

**Author:** Prathamesh Kisan Satre  
**Program:** NetworkWalks Cybersecurity Program  
**Batch:** B084B  
**Week:** 04  
**Project:** Mediroza General Hospital Penetration Testing
