# EMPASS Security Requirements Document
## Emmory University Hospital
### Created by: Abraham Ampong
![Platform](https://img.shields.io/badge/Platform-AWS%20PaaS-orange?logo=amazon-aws)
![Compliance](https://img.shields.io/badge/Compliance-HIPAA%20%7C%20PCI--DSS-blue)
![Environment](https://img.shields.io/badge/Industry-Healthcare-red)
Effective date: March 2025
## 📋 Project Overview
Emmory University Hospital is acquiring **EMPASS**, an AWS Platform as a Service (PaaS) solution [cite: 43]. The hospital will develop a web-based application integrated with a backend database hosted on the AWS cloud platform [cite: 44]. 

### System Functionality & Data Flow
* **Patient Web Interface:** Patients can use the web interface to view/schedule appointments and securely pay bills [cite: 45, 47].
* **Data Transmitted & Stored:** The system processes and stores highly regulated information, including medical history, billing records, payment card information (PCI), and laboratory results [cite: 46].
* **Architecture Flow:** `Browser (User) <---> HTTP Request/Result <---> Web Application Server <---> SQL Statement/Result <---> Database` [cite: 50].

Due to the highly regulated nature of this data, EMPASS must strictly satisfy and enforce requirements across access control, accountability, authentication, authorization, confidentiality, integrity, availability, HIPAA, and PCI-DSS [cite: 48, 49, 56].

---

## ❓ Project Meeting FAQ (Auditor & Security Analyst Reference)
During project meetings, the following fundamental questions guide the implementation and validation of the EMPASS system [cite: 51]:

1. **What kind of Data will be stored or handled by this system?**
   * *Answer:* Protected Health Information (PHI) (medical history, lab results) and Cardholder Data (CHD) (billing and payment card info) [cite: 46].
2. **Where will the data reside?**
   * *Answer:* Within the web application server architecture and backend database hosted on the AWS PaaS cloud platform [cite: 44, 50].
3. **How will the data be protected?**
   * *Answer:* Through a combination of technical, physical, and administrative safeguards mandated by HIPAA and PCI-DSS [cite: 57].
4. **How are we ensuring the Confidentiality of Data?**
   * *Answer:* By applying robust end-to-end encryption (at rest and in transit) and need-to-know access controls [cite: 57].
5. **How are we ensuring the Integrity of Data?**
   * *Answer:* By utilizing data validation checks, authorization controls, and electronic mechanisms to prevent/detect unauthorized modifications [cite: 57].
6. **How are we ensuring the Availability of data and systems?**
   * *Answer:* Through AWS cloud infrastructure resilience, automated data backups, emergency mode operation capabilities, and comprehensive disaster recovery plans [cite: 57].
7. **Which security standards and frameworks does this project/system fall under?**
   * *Answer:* Emmory's Access Control Policy, HIPAA Security & Privacy Rules, and PCI-DSS [cite: 48, 54, 55].

---

## 🔒 HIPAA Security & Privacy Requirements

### 1. Administrative Safeguards
| Category | Requirement Details |
| :--- | :--- |
| **Security Management** | • Implement risk management measures to reduce system risks to appropriate levels [cite: 57].<br>• Apply workforce sanctions for security policy non-compliance [cite: 57].<br>• Regularly review activity logs, access reports, and security incident tracking reports [cite: 57]. |
| **Assigned Security Responsibility** | • Designate a dedicated security official responsible for developing and implementing security policies [cite: 57]. |
| **Workforce Security** | • Enforce procedures ensuring only authorized personnel have access to ePHI [cite: 57].<br>• Establish formal workforce clearance and termination processes [cite: 57]. |
| **Information Access Management** | • Implement policies and procedures authorizing access to ePHI only when aligned with necessary job functions [cite: 57]. |
| **Security Awareness & Training** | • Provide ongoing security training for all workforce members and management [cite: 57].<br>• Implement regular security updates and reminders [cite: 57]. |
| **Security Incident Procedures** | • Establish procedures to identify, respond to, mitigate, and document suspected or known security incidents [cite: 57]. |
| **Contingency Plan** | • Develop an emergency response contingency plan covering data backups, disaster recovery, and emergency mode operations [cite: 57]. |
| **Evaluation** | • Conduct periodic technical and non-technical evaluations to assess the ongoing effectiveness of security policies [cite: 57]. |

### 2. Physical Safeguards
* **Facility Access Controls:** Implement policies and procedures to limit physical access to electronic information systems and their hosting facilities, ensuring strictly authorized access [cite: 57].
* **Workstation Use & Security:** Define the appropriate use/physical attributes of workstations accessing ePHI [cite: 57]. Implement physical safeguards to restrict unauthorized access to these workstations [cite: 57].
* **Device and Media Controls:** Enforce clear procedures for receiving, removing, reusing, backing up, and disposing of hardware or electronic media containing ePHI [cite: 57].

### 3. Technical Safeguards
* **Access Control:** Configure electronic information systems to grant access rights only to authorized individuals or software programs [cite: 57].
* **Audit Controls:** Implement mechanisms to record and examine all user and system activity within information systems containing or using ePHI [cite: 57].
* **Data Integrity:** Apply policies, procedures, and electronic verification mechanisms to corroborate that ePHI has not been improperly altered, tampered with, or destroyed [cite: 57].
* **Person or Entity Authentication:** Establish rigorous procedures to verify that any person or entity seeking access to ePHI is exactly who they claim to be [cite: 57].
* **Transmission Security:** Guard against unauthorized access to ePHI transmitted over electronic communications networks using integrity controls and strong encryption [cite: 57].

### 4. Privacy Requirements Matrix
- [ ] **Access Control & Authorization:** Enforce Role-Based Access Control (RBAC) [cite: 57]. Mandate unique user identification (usernames, passwords, and Multi-Factor Authentication) and restrict access to a strict need-to-know basis [cite: 57].
- [ ] **Minimum Necessary Standard:** Configure EMPASS to collect, use, and disclose only the minimum necessary PHI required. Ensure data fields, reports, and exports omit unnecessary sensitive details by default [cite: 57].
- [ ] **Data Encryption:** Ensure end-to-end encryption for PHI during transmission (TLS 1.2+ or higher) and at rest (AES-256 or equivalent) along with secure cryptographic key management [cite: 57].
- [ ] **User Privacy Rights:** Provide patient mechanisms to access their PHI, request record amendments, and receive an accounting of disclosures [cite: 57]. Embed accessible privacy notices on the web interface [cite: 57].
- [ ] **Audit Controls & Monitoring:** Maintain comprehensive logs tracking user access to PHI, system changes, and data exports [cite: 57]. Retain logs according to HIPAA standards and review for anomalies [cite: 57].
- [ ] **Data Integrity & Quality:** Enforce validation checks on data inputs and updates to ensure PHI remains accurate, complete, and protected against unauthorized alteration [cite: 57].
- [ ] **Session Management:** Mandate automatic log-offs and session timeouts following periods of user inactivity, complemented by visible session indicators [cite: 57].
- [ ] **Secure Storage & Hosting:** Host the EMPASS application within a verified HIPAA-compliant environment, ensuring signed Business Associate Agreements (BAAs) are in place for all cloud/hosting providers [cite: 57].
- [ ] **Breach Notification & Incident Response:** Establish strict processes to detect, respond to, and report any PHI breach within mandated legal timeframes, including immediate user notification workflows [cite: 57].
- [ ] **Third-Party Management:** Validate that all third-party vendors or service providers possessing access to PHI execute BAAs and follow equivalent HIPAA safeguards [cite: 57].
- [ ] **Training & Awareness:** Require all users and administrators to complete HIPAA training, supplemented by ongoing contextual security reminders within the interface [cite: 57].
- [ ] **Data Retention & Disposal:** Implement defined data retention schedules for PHI and guarantee the secure, unrecoverable disposal of electronic and printed data formats [cite: 57].

---

## 💳 PCI-DSS Security Requirements
### Requirement 1: Install & Maintain Network Security Controls (NSCs)

To secure cardholder data environments (CDE) involved in patient billing workflows, the EMPASS platform must execute the following network security measures [cite: 46, 57]:

1. **Deploy Network Security Controls (NSCs):** Implement firewalls, cloud security groups, Web Application Firewalls (WAFs), or equivalent cloud native technologies to actively manage and filter network traffic [cite: 57].
2. **Restrict Inbound & Outbound Traffic:** Limit network communication to only explicitly necessary business traffic [cite: 57]. Enforce a "deny-all" rule by default for all other unspecified traffic [cite: 57].
3. **Network Segmentation:** Utilize network segmentation architectures to isolate the Cardholder Data Environment (CDE) from broader hospital networks, reducing PCI audit scope and compliance risks [cite: 57].
4. **Secure Network Perimeter:** Apply NSCs to build a functional Demilitarized Zone (DMZ) between untrusted networks (such as the public internet) and internal systems storing, processing, or transmitting credit card info [cite: 57].
5. **Secure Internal Network Traffic:** Ensure that any internal hospital network communication involving cardholder data is fully encrypted and hidden from unnecessary internal visibility [cite: 57].
6. **Review and Manage NSC Rules:** Establish scheduled operational routines to review firewall and NSC rule bases every **6 months**, purging or disabling any outdated or unnecessary rules and services [cite: 57].
7. **Document Network Diagram:** Maintain an up-to-date, comprehensive network diagram showing all cardholder data pathways, interconnecting components, and active security controls [cite: 57].
8. **Change Control Management:** Apply a formal, authorized change control process to any firewall or NSC configuration modification to avoid introducing security vulnerabilities [cite: 57].
9. **Cloud/Web-Specific Security Controls:** Leverage cloud-specific security infrastructure including virtual firewalls, secure API gateways, and Zero Trust network access controls to tightly monitor and isolate system components [cite: 57].
