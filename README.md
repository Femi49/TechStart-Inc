# AWS Cloud Migration Risk Assessment & ISO 27001:2022 GRC Implementation

![ISO 27001](https://img.shields.io/badge/ISO_27001-2022-blue?style=for-the-badge&logo=iso&logoColor=white)
![NIST CSF](https://img.shields.io/badge/NIST-CSF_2.0-00599C?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-Cloud_Security-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![GRC](https://img.shields.io/badge/Domain-GRC-2E8B57?style=for-the-badge)
![Risk Assessment](https://img.shields.io/badge/Focus-Risk_Assessment-red?style=for-the-badge)
![Risk Management](https://img.shields.io/badge/Focus-Risk_Management-orange?style=for-the-badge)
![Asset Management](https://img.shields.io/badge/Focus-Asset_Management-purple?style=for-the-badge)
![Cloud Migration](https://img.shields.io/badge/Project-Cloud_Migration-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Ongoing-success?style=for-the-badge)
![Portfolio](https://img.shields.io/badge/Project-Portfolio-blueviolet?style=for-the-badge)

### A Simulated GRC Portfolio Project | TechStart Inc.

## Project Overview

Cloud migration introduces opportunities for scalability, operational efficiency, and improved business resilience. However, moving sensitive customer information from on-premises infrastructure to a cloud environment also introduces security, regulatory, and operational risks.

This project presents a simulated Governance, Risk, and Compliance (GRC) assessment for **TechStart Inc.**, a fictional B2B SaaS company migrating a customer database containing more than 5 million records from its on-premises infrastructure to Amazon Web Services (AWS).

The company intends to strengthen its information security management practices and pursue **ISO/IEC 27001:2022 certification** to meet enterprise customer requirements.

I approached this project from the perspective of a GRC Analyst, focusing on identifying critical information assets, evaluating migration risks, mapping relevant ISO 27001:2022 Annex A controls, and developing risk treatment recommendations.

The objective was to demonstrate how a GRC professional can support secure cloud adoption through structured risk assessment, control mapping, and governance documentation.

> **Project Classification:** Simulated Portfolio Project. TechStart Inc. is fictional. The assessment demonstrates a proposed GRC approach and does not represent an actual production migration or ISO 27001 certification.

---

## Business Scenario

TechStart Inc. is experiencing business growth and plans to migrate its customer database and supporting applications from an on-premises environment to AWS.

The migration involves:

- More than 5 million customer records.
- Personally Identifiable Information (PII).
- Customer billing and usage information.
- Production, staging, development, and disaster recovery environments.
- Cloud infrastructure, databases, applications, APIs, and administrative endpoints.

The company wants to improve scalability, availability, data protection, and security governance while preparing for ISO 27001:2022 certification.

As the GRC Analyst, I was tasked with evaluating the security and compliance implications of this migration.

## Project Objectives

1. Identify and classify critical information assets.
2. Establish asset ownership and accountability.
3. Identify risks associated with the migration to AWS.
4. Assess inherent risks using a 5×5 risk assessment methodology.
5. Map identified risks to relevant ISO 27001:2022 Annex A controls.
6. Develop a control register and evaluate proposed control effectiveness.
7. Establish appropriate risk treatment strategies.
8. Develop a risk appetite and tolerance framework.
9. Produce documentation that supports an ISO 27001:2022-aligned ISMS.

---

## Frameworks and Standards

| Framework / Standard | Application |
|---|---|
| ISO/IEC 27001:2022 | ISMS requirements and risk management |
| ISO/IEC 27002:2022 | Information security control guidance |
| NIST Cybersecurity Framework 2.0 | Cybersecurity risk governance and management |
| GDPR | Data protection considerations for personal information |
| AWS Security Best Practices | Cloud security recommendations |

---

## Key Activities Performed

### 1. Information Asset Identification

Developed an information asset register covering critical infrastructure and information assets across the company's cloud environments.

Assets included:

- Customer production database.
- Staging and development databases.
- Disaster recovery database.
- SaaS web application.
- Backend APIs.
- AWS production and DR accounts.
- VPCs and security groups.
- S3 backup buckets.
- AWS Key Management Service (KMS) encryption keys.
- CI/CD pipeline.
- Administrative endpoints.
- SIEM and monitoring infrastructure.

The register included asset owners, environments, asset types, information classifications, confidentiality, integrity, and availability ratings, and relevant ISO 27001 Annex A controls.

### 2. Risk Assessment

Identified and assessed nine migration-related information security risks.

The assessment considered:

- Data protection and unauthorized disclosure.
- Excessive privileges and unauthorized access.
- Data interception during migration.
- Application and API vulnerabilities.
- Infrastructure availability.
- Regulatory and privacy compliance.
- Third-party cloud provider dependency.
- Endpoint security and privileged credential compromise.
- Backup and disaster recovery failures.

A 5×5 Likelihood × Impact methodology was used to determine inherent risk levels.

### 3. ISO 27001:2022 Annex A Control Mapping

Mapped identified risks to relevant Annex A controls, including:

- A.5.9 – Inventory of information and other associated assets.
- A.5.14 – Information transfer.
- A.5.15 – Access control.
- A.5.16 – Identity management.
- A.5.19 – Information security in supplier relationships.
- A.5.23 – Information security for use of cloud services.
- A.5.31 – Legal, statutory, regulatory and contractual requirements.
- A.5.34 – Privacy and protection of PII.
- A.8.2 – Privileged access rights.
- A.8.13 – Information backup.
- A.8.15 – Logging.
- A.8.16 – Monitoring activities.
- A.8.24 – Use of cryptography.
- A.8.28 – Secure coding.

### 4. Control Register Development

Developed a control register to document proposed security controls and their governance requirements.

The register included:

- Control name and description.
- Applicable framework.
- ISO 27001 Annex A reference.
- Control owner.
- Implementation or review frequency.
- Effectiveness status.
- Decision rationale.

### 5. Risk Treatment Planning

Developed a risk treatment plan using the following treatment options:

- Mitigate
- Accept
- Transfer
- Avoid

Each treatment entry identified the associated risk, responsible owner, proposed completion date, treatment status, and recommended actions.

### 6. Risk Appetite and Tolerance

Developed a risk appetite framework covering:

- Data privacy.
- Cybersecurity.
- Operational risk.
- Financial risk.
- Reputational risk.
- Compliance risk.
- Legal risk.
- Third-party risk.
- Strategic risk.

The framework established proposed tolerance thresholds to support consistent risk evaluation and escalation.

---

## Risk Assessment Summary

Nine migration risks were identified and assessed.

| Risk ID | Risk Description | Inherent Score | Risk Level |
|---|---|---:|---|
| MR-01 | Misconfigured S3 storage exposing customer data | 20 | Critical |
| MR-02 | Excessive IAM permissions | 15 | High |
| MR-03 | Unencrypted data transmission | 10 | Moderate |
| MR-04 | Insufficiently tested application/API vulnerabilities | 12 | Moderate |
| MR-05 | Single availability zone causing service disruption | 12 | Moderate |
| MR-06 | Incomplete data protection documentation | 12 | Moderate |
| MR-07 | AWS supplier dependency and service disruption | 8 | Moderate |
| MR-08 | Compromised privileged credentials through weak endpoint security | 16 | High |
| MR-09 | Untested backup restoration procedures | 15 | High |

### Risk Distribution

| Risk Level | Number of Risks |
|---|---:|
| Critical | 1 |
| High | 3 |
| Moderate | 5 |
| Low | 0 |
| **Total** | **9** |

**Risk scoring:** Inherent risk = Likelihood × Impact, before considering existing controls.

Risk bands:
- Critical: 20–25
- High: 13–19
- Moderate: 7–12
- Low: 1–6

---

## Recommended Security Controls

The assessment proposed the following security measures:

| Security Area | Recommended Controls |
|---|---|
| Identity and Access Management | Least privilege, MFA, RBAC, privileged access reviews |
| Data Protection | Encryption at rest and in transit, S3 Block Public Access |
| Cloud Security | Secure configurations, AWS Config, cloud activity monitoring |
| Application Security | Secure code reviews, SAST, DAST, vulnerability assessments |
| Network Security | Network segmentation, security groups, secure connectivity |
| Endpoint Security | EDR, disk encryption, patch management, secure authentication |
| Logging and Monitoring | AWS CloudTrail, centralized logging, security event monitoring |
| Business Continuity | Multi-AZ architecture, backups, restore testing, DR planning |
| Third-Party Risk | Supplier due diligence, contractual reviews, ongoing monitoring |
| Privacy Compliance | Data mapping, Records of Processing Activities, DPIA where required |

---

## Project Deliverables

The project produced the following GRC documentation:

| Deliverable | Description |
|---|---|
| Data Classification Policy | organization's formal rulebook for labeling data by sensitivity, risk, and regulatory value |
| AWS Migration Memo | Internal Memo to all staff informing them of the a migration workshop |
| Asset Pre-Workshop Register | Identifies critical assets, owners, classifications, and environments |
| Risk Register | Documents nine identified migration risks and inherent scores |
| Risk Assessment Methodology | Defines likelihood, impact, and risk rating criteria |
| Annex A Mapping | Maps identified risks to relevant ISO 27001:2022 controls |
| Control Register | Documents proposed controls, ownership, frequency, and effectiveness status |
| Risk Treatment Plan | Defines treatment options, responsibilities, and proposed actions |
| Risk Appetite Statement | Establishes proposed risk appetite categories and tolerance thresholds |

---

## Skills Demonstrated

- Governance, Risk and Compliance (GRC).
- Information Security Risk Assessment.
- ISO 27001:2022.
- ISO 27002:2022.
- Asset Inventory and Classification.
- Risk Register Development.
- 5×5 Risk Scoring.
- Risk Treatment Planning.
- Control Mapping and Gap Identification.
- Cloud Security Governance.
- AWS Risk Management.
- Data Protection and Privacy.
- Third-Party Risk Management.
- ISMS Documentation.
- Security Policy and Control Development.

---

## Key Takeaways

This project reinforced the importance of integrating security governance into cloud migration planning rather than treating compliance as an activity that happens after deployment.

Some of the key lessons include:

1. Asset visibility is essential for effective risk management.
2. Cloud misconfiguration can expose sensitive information even when the underlying cloud provider has strong security capabilities.
3. IAM governance must address excessive permissions and privileged access.
4. Backup availability does not automatically guarantee recoverability.
5. Security controls must be supported by documented evidence and periodic testing.
6. ISO 27001 compliance requires more than mapping risks to Annex A controls; organizations must establish, operate, monitor, and continually improve their ISMS.

---

## Important Project Disclaimer

This is a simulated GRC portfolio project developed for practical learning and professional demonstration.

The identified risks, control statuses, treatment decisions, owners, and timelines are scenario-based assumptions. They should not be interpreted as evidence of actual implementation, independent control testing, successful production migration, or ISO 27001 certification.

The Annex A mappings are proposed control references. Their applicability should be evaluated and justified through the organization's Statement of Applicability (SoA).

---

## Author

**Cybersecurity GRC Analyst | Legal Professional**

Interested in information security governance, cloud security, risk management, privacy, and regulatory compliance.

**LinkedIn:** https://www.linkedin.com/in/femi-awoyomi/ 

---
