# ACSC Essential Eight Maturity Assessment

**Cybersecurity Risk Assessment | University Portfolio Project**

**Framework:** Australian Signals Directorate (ASD) Essential Eight Maturity Model, November 2023 edition  
**Assessment date:** 12 December 2026  
**Case study:** Juniper Ledger Bookkeeping Pty Ltd  
**Role:** Student cybersecurity assessor

## Project Overview

This project presents a structured cybersecurity maturity assessment of **Juniper Ledger Bookkeeping Pty Ltd**, a fictional bookkeeping organisation handling sensitive financial, payroll and identity information.

Using the Australian Cyber Security Centre's **Essential Eight** framework, I evaluated the organisation's existing controls, documented evidence-based security gaps, assigned maturity levels and developed a prioritised improvement roadmap.

The goal was to identify practical ways to reduce the likelihood and impact of cyber incidents while accounting for operational constraints, technology dependencies and budget limitations.

> **Project scope:** Educational case-study assessment based on provided scenario exhibits, interviews and configuration descriptions. This was not a live penetration test, production deployment or independently certified audit.

## Project Objectives

- Assess all eight mitigation strategies against the Essential Eight Maturity Level 1 criteria.
- Evaluate evidence quality and distinguish implemented, partially implemented and missing controls.
- Identify vulnerabilities affecting endpoints, identity, applications and backups.
- Recommend actionable improvements and prioritise urgent security risks.
- Develop a costed remediation roadmap toward Maturity Level 1.

## Assessment Methodology

1. **Asset and environment review:** Examined endpoints, Windows servers, Microsoft 365, remote access, business applications and backup infrastructure.
2. **Evidence evaluation:** Mapped case-study exhibits, interview statements and configuration observations to individual control requirements, recording evidence quality.
3. **Maturity scoring:** Rated each requirement as Met, Not met, Partial or Not applicable, then determined strategy-level maturity. A partial requirement did not satisfy the full ML1 criterion.
4. **Risk analysis:** Documented the exposure created by each control gap, including potential credential theft, ransomware and data loss.
5. **Remediation planning:** Defined recommended controls, owners, estimated costs, implementation effort and target dates.

## Assessment Results

**Overall outcome: Maturity Level 0 across all eight strategies.** Each strategy had at least one unmet Maturity Level 1 requirement. The proposed six-month target was ML1 for every strategy, not a verified achieved state.

| Essential Eight strategy | Assessed level | Main finding |
| --- | --- | --- |
| Application control | ML0 | No enforced application allowlisting; users could install software freely. |
| Patch applications | ML0 | Incomplete asset discovery and vulnerability scanning; outdated PDF software. |
| Configure Microsoft Office macro settings | ML0 | Users could enable macros and modify security settings. |
| User application hardening | ML0 | Missing centrally enforced browser controls and ad blocking. |
| Restrict administrative privileges | ML0 | Shared administrator credentials and privileged accounts used for routine work. |
| Patch operating systems | ML0 | Unsupported workstations and overdue server updates. |
| Multi-factor authentication | ML0 | MFA gaps in VPN, business services and website administration. |
| Regular backups | ML0 | Backups accessible to ordinary users, no current protected offline copy and no complete restore test. |

## Selected Security Findings and Recommendations

### 1. Identity and privileged access
- **Finding:** Privileged accounts were used for daily email and browsing; some services lacked MFA and a shared local administrator password was exposed.
- **Recommendation:** Separate privileged and standard accounts, enforce MFA, remove unnecessary access and introduce unique managed local administrator passwords.

### 2. Endpoint security and patch management
- **Finding:** Unsupported operating systems, outdated applications and gaps in vulnerability scanning reduced visibility into exploitable weaknesses.
- **Recommendation:** Replace or upgrade unsupported systems, implement managed patching and establish regular asset discovery and vulnerability scanning.

### 3. Application and browser protection
- **Finding:** No centrally enforced application allowlist; staff could modify browser and macro security settings.
- **Recommendation:** Pilot application control in audit mode, enforce approved-software policies and centrally manage browser and Office macro protections.

### 4. Backup resilience
- **Finding:** Staff could read or modify backup files, offsite copies were outdated and a complete restoration exercise had not been documented.
- **Recommendation:** Restrict backup access, add protected offsite copies, establish retention requirements and perform documented restore tests.

### 5. Additional security observations
The assessment also identified case-study concerns outside the eight core strategies, including former-user accounts, phishing follow-up, sensitive-document retention, network segmentation and third-party remote access. These were recorded separately so they did not distort the Essential Eight maturity ratings.

## Remediation Roadmap

I developed a ten-workstream remediation plan covering:

1. Immediate account, password and MFA improvements.
2. Backup protection and restoration testing.
3. File-server upgrades and overdue operating system patches.
4. Replacement of unsupported workstations.
5. VPN MFA improvements.
6. Centralised endpoint, macro and browser management.
7. Application control deployment following a monitored pilot.
8. Vulnerability scanning and asset discovery.
9. Incident response, continuity planning and awareness training.
10. Sensitive-data retention and access clean-up.

### Budget and delivery considerations

| Planning metric | Case-study estimate |
| --- | ---: |
| Total remediation plan | A$24,150 |
| Available budget range | A$15,000–A$20,000 |
| Amount above maximum budget | A$4,150 |
| Target maturity | ML1 across all eight strategies |
| Planned target date | 11 June 2027 |

Costs are illustrative, exclude GST and require vendor validation. The plan explored using existing IT support hours, lower-cost replacements and phased work to address the budget gap. The target date represents a proposed outcome, not completed remediation.

## Skills Demonstrated

- **Cybersecurity frameworks:** Mapping controls and evidence to ASD Essential Eight requirements.
- **Security risk assessment:** Identifying gaps, analysing exposure and prioritising treatment.
- **Endpoint and identity security:** Assessing patching, application control, MFA and administrative privileges.
- **Business continuity:** Evaluating backup protection, recovery testing and resilience.
- **Security governance:** Documenting findings, evidence quality, remediation owners and delivery constraints.
- **Technical reporting:** Translating security observations into clear recommendations for decision-makers.

## Project Deliverable

The completed assessment worksheet contains:

- An eight-strategy maturity summary.
- Requirement-level evidence, ratings and findings.
- Recommendations for each mitigation strategy.
- Additional security observations outside the Essential Eight.
- A prioritised, budgeted remediation roadmap.

**Suggested repository attachment:** `02_Assessment_Worksheet_Completed.xlsx`, if the coursework and supplied case-study material are approved for public sharing. Remove any confidential or restricted information before publishing.

## Key Learnings

This assessment demonstrated that security maturity depends on consistent implementation across **every required control**, not simply having security products installed. I gained experience assessing the quality of available evidence, identifying gaps between stated policies and observed configurations, and proposing improvements that balance risk reduction with budget and operational feasibility.

## References and Disclaimer

- [Australian Cyber Security Centre: Essential Eight](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight)

This repository documents an educational case study using the November 2023 Essential Eight Maturity Model. It does not represent a live organisational assessment, an official ASD endorsement or evidence that the proposed changes have been deployed.
