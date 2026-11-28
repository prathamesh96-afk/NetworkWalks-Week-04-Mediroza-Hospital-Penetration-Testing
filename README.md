# NetworkWalks B084B – Week 04
# Mediroza General Hospital – Penetration Testing

**Program:** NetworkWalks Cybersecurity Program  
**Batch:** B084B  
**Author:** Prathamesh Kisan Satre  
**Target:** Mediroza Hospital  
**Assessment Type:** Black-Box Penetration Testing  
**Environment:** Kali Linux & Windows 

---

## 1. Project Overview

This repository documents my Week 04 practical project as part of the NetworkWalks Cybersecurity Program.

The project focuses on identifying and understanding web application security vulnerabilities through the Mediroza General Hospital assessment environment.

During this practical, I explored SQL injection, patient document security, PDF encryption, password auditing, hash calculation and directory listing.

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

The assessment identified a reported SQL injection weakness associated with the authentication functionality.

The practical demonstrated unauthorized access to patient-report documents in the training assessment.

### Security Risks

| Risk | Potential Impact | Severity |
|---|---|---|
| SQL Injection | Unauthorized application access and potential database compromise | Critical |
| Authentication Weakness | Unauthorized access to restricted functionality | High |
| Patient Document Exposure | Confidentiality and privacy breach | Critical |
| Improper Access Control | Users may access resources beyond their permissions | High |

### Screenshots and Evidence

#### 1. Patient Report 1

![Patient Report 1](Screenshots/Patient_report1.png)

#### 2. Patient Report 2

![Patient Report 2](Screenshots/Patient_report2.png)

#### 3. Patient Report 3

![Patient Report 3](Screenshots/patient_report3.png)

#### 4. Patient Records

![Patient Records](Screenshots/pateint%20records.png)

**Security Observation:**

Access to confidential patient documents represents a serious information-security risk. Patient records should be protected through proper authentication, authorization and server-side access controls.

---

# 4. Milestone 2 – Data Extraction and PDF Security

## PDF Encryption, Hash Calculation and Password Auditing

### Activities Performed

The second milestone focused on examining PDF document protection and understanding password security.

I explored hash calculation and used John the Ripper (JTR) for password auditing in the assigned practical environment.

### Topics Covered

- PDF encryption and password protection.
- Hash extraction concepts.
- Hash calculation.
- Password auditing using John the Ripper.
- Password strength and document confidentiality.

### Tools Used

- John the Ripper (JTR)
- Hash Calculator
- Kali Linux
- PDF Security Utilities

### Screenshots and Evidence

#### 5. Hash Calculator

![Hash Calculator](Screenshots/Hash_Calculator.png)

#### 6. Password Crack – John the Ripper

![Password Crack](Screenshots/Password_crack1.png)

### Security Risks

| Risk | Potential Impact | Severity |
|---|---|---|
| Weak PDF Password | Unauthorized document access | High |
| Weak Encryption Configuration | Reduced document confidentiality | High |
| Weak Password Selection | Increased risk of password compromise | High |
| Inadequate Document Protection | Exposure of sensitive information | High |

**Security Observation:**

Password-protected documents require strong encryption and appropriately selected passwords. Sensitive documents should never rely only on weak password protection.

---

# 5. Milestone 3 – Information Exposure

## Directory Listing and Sensitive Information Disclosure

### Activities Performed

The third milestone focused on identifying information exposure risks within the assigned assessment environment.

During the practical, I observed an active directory listing associated with the `/old` directory.

The directory listing behaviour can expose files and directory structures that should not be publicly accessible.

### Areas Studied

- Directory listing configuration.
- Publicly accessible directories.
- Information disclosure.
- File and directory exposure.
- Sensitive information protection.
- Metadata and information-security risks.

### Screenshot and Evidence

#### 7. Directory Listing – Index of /old

![Directory Listing](Screenshots/listing%20directory.png)

### Security Risks

| Risk | Potential Impact | Severity |
|---|---|---|
| Active Directory Listing | Disclosure of internal file structure | Medium |
| Exposed Sensitive Files | Unauthorized access to confidential information | Critical |
| Legacy Directory Exposure | Disclosure of outdated application resources | High |
| Metadata Disclosure | Exposure of internal organizational information | Medium |
| Improper File Permissions | Unauthorized access to restricted resources | High |

**Security Observation:**

Directory indexing should be disabled where unnecessary. Sensitive files, backups and legacy resources should not be publicly accessible.

**Additional Assessment Objective:**

The project brief also requires assessment of employee salary and shareholder information exposure. These findings should be recorded only when supported by authorized, redacted evidence. No unverified exposure is claimed here.

---

# 6. Overall Risk Assessment

The following table summarizes the potential risks identified or examined during the practical.

| Vulnerability | Risk Level |
|---|---|
| SQL Injection | Critical |
| Patient Report Exposure | Critical |
| Authentication Weakness | High |
| Weak PDF Password Protection | High |
| Weak Encryption Configuration | High |
| Directory Listing | Medium |
| Legacy Directory Exposure | High |
| Metadata Disclosure | Medium |

**Note:** Severity ratings are preliminary assessments based on the reported impact. Final ratings require validation against the actual evidence and assessment scope.

---

# 7. Recommendations and Remediation

### SQL Injection

- Use parameterized SQL queries.
- Implement server-side input validation.
- Apply least-privilege database permissions.
- Avoid exposing database error messages.
- Conduct regular secure-code reviews.

### Patient Information Security

- Implement role-based access control.
- Restrict access to confidential patient documents.
- Verify authorization on every document request.
- Maintain appropriate access logs.
- Encrypt sensitive information.

### PDF Security

- Use strong encryption configurations.
- Apply strong document passwords where appropriate.
- Protect document storage and access.
- Review document-sharing permissions.

### Directory Listing

- Disable directory indexing where unnecessary.
- Restrict access to legacy directories.
- Remove unnecessary public files.
- Apply appropriate server-side permissions.

### Information Disclosure

- Avoid exposing sensitive metadata.
- Restrict access to backups and internal files.
- Review public-facing directories.
- Perform regular security assessments.

---

# 8. Learning Outcomes

Through this Week 04 practical, I gained exposure to:

- Black-box penetration testing.
- SQL injection and web application security.
- Authentication and access-control weaknesses.
- Patient document security.
- PDF encryption and password auditing.
- Hash calculation and hash analysis.
- John the Ripper.
- Directory listing and information disclosure.
- Security risk classification.
- Vulnerability remediation.
- Professional penetration-testing documentation.

---

# 9. Repository Structure

```text
NetworkWalks-Week-04-Mediroza-Hospital-Penetration-Testing/
│
├── README.md
│
├── Screenshots/
│   ├── Patient_report1.png
│   ├── Patient_report2.png
│   ├── patient_report3.png
│   ├── pateint records.png
│   ├── Hash_Calculator.png
│   ├── Password_crack1.png
│   └── listing directory.png
│
└── Report/
    └── Mediroza-Penetration-Testing-Report.pdf
```

---

# 10. Disclaimer

This repository documents educational cybersecurity assessment activities conducted as part of the NetworkWalks Cybersecurity Program.

All testing must remain within the written authorization and approved assessment scope.

Confidential patient records, employee information, passwords, private database contents and sensitive documents must not be published or distributed.

Evidence included in this repository should be appropriately redacted.

---

# 11. Acknowledgement

Thanks to **NetworkWalks** and **Waqas Karim (CCIE)** for their guidance and the opportunity to gain practical exposure to web application security and penetration testing.

---

**Author:** Prathamesh Kisan Satre  
**Program:** NetworkWalks Cybersecurity Program  
**Batch:** B084B  
**Week:** 04  
**Project:** Mediroza General Hospital Penetration Testing
