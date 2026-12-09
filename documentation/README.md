# IAM Access Review and Security Audit Documentation

## Overview

This folder contains the planned technical documentation, security assessment procedures, identity governance policies, access certification procedures, risk assessment methodology, and remediation documentation for my IAM Access Review and Security Audit project.

The documentation will support a structured security assessment within a simulated enterprise Active Directory environment.

## Documentation Objectives

- Establish IAM security audit procedures.
- Document identity governance requirements.
- Define access certification procedures.
- Assess employee account ownership.
- Identify inactive and orphaned accounts.
- Review privileged account assignments.
- Identify excessive access permissions.
- Validate Role-Based Access Control.
- Assess separation of duties.
- Review security event logs.
- Document security findings.
- Establish risk assessment procedures.
- Develop security remediation plans.
- Validate corrective actions.
- Produce professional security audit reports.

## Planned Technical Documentation

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-IAM-Audit-Project-Overview.md | Project objectives and assessment scope | Pending |
| 02 | 02-Lab-Environment-Configuration.md | Virtual lab infrastructure and configuration | Pending |
| 03 | 03-Identity-Governance-Policy.md | Identity governance requirements and responsibilities | Pending |
| 04 | 04-Access-Review-Policy.md | Periodic access review requirements | Pending |
| 05 | 05-Employee-Identity-Inventory.md | Employee identities and account ownership | Pending |
| 06 | 06-Inactive-Account-Assessment.md | Inactive account identification and review | Pending |
| 07 | 07-Orphaned-Account-Assessment.md | Account ownership verification | Pending |
| 08 | 08-Disabled-Account-Assessment.md | Disabled and terminated employee account review | Pending |
| 09 | 09-Privileged-Account-Audit.md | Administrative access assessment | Pending |
| 10 | 10-Service-Account-Audit.md | Service account ownership and security review | Pending |
| 11 | 11-Security-Group-Audit.md | Security group membership assessment | Pending |
| 12 | 12-Resource-Permission-Audit.md | NTFS and SMB permission assessment | Pending |
| 13 | 13-Least-Privilege-Assessment.md | Excessive access identification | Pending |
| 14 | 14-Separation-of-Duties-Assessment.md | Conflicting role and access assessment | Pending |
| 15 | 15-Access-Certification-Procedures.md | Employee access certification workflow | Pending |
| 16 | 16-Windows-Security-Event-Analysis.md | Security event monitoring and analysis | Pending |
| 17 | 17-Security-Risk-Assessment.md | Risk identification and classification | Pending |
| 18 | 18-Security-Remediation-Plan.md | Approved corrective actions and rollback procedures | Pending |
| 19 | 19-Post-Remediation-Validation.md | Security control retesting and validation | Pending |
| 20 | 20-Final-IAM-Security-Audit-Report.md | Final audit findings and recommendations | Pending |

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Network | 192.168.75.0/24 |
| Server IP Address | 192.168.75.10 |
| Client IP Address | 192.168.75.20 |
| DNS Server | 192.168.75.10 |
| Automation | Windows PowerShell 5.1 |
| Directory Services | Active Directory Domain Services |
| File System | NTFS |
| File Sharing | SMB |
| Security Monitoring | Windows Event Viewer |

## Project Dependencies

This project builds upon the previous IAM portfolio projects:

- Project 01: Active Directory Home Lab
- Project 02: User Onboarding and Offboarding
- Project 03: Role-Based Access Control

The existing Active Directory infrastructure, fictional employee identities, security groups, and approved resource permission matrix will provide the baseline for this security assessment.

## Fictional Employee Inventory

| Employee ID | Employee Name | Username | Department | Job Role |
|---|---|---|---|---|
| EMP001 | James Carter | jcarter | IT | Systems Administrator |
| EMP002 | Sarah Mitchell | smitchell | HR | HR Specialist |
| EMP003 | Michael Brooks | mbrooks | Finance | Financial Analyst |
| EMP004 | Jessica Morgan | jmorgan | Operations | Operations Specialist |
| EMP005 | David Wilson | dwilson | Sales | Sales Representative |
| EMP006 | Ashley Parker | aparker | Management | Department Manager |
| EMP007 | Robert Davis | rdavis | Help Desk | IT Support Specialist |

All employee identities are fictional.

## Proposed Security Assessment Accounts

| Account | Simulated Security Condition |
|---|---|
| lab.inactive01 | Potentially inactive account |
| lab.orphan01 | Missing ownership record |
| lab.former01 | Former employee account remains enabled |
| lab.excess01 | Excessive security group membership |
| lab.privileged01 | Unapproved privileged access |
| lab.transfer01 | Retained previous departmental access |
| lab.temporary01 | Expired temporary access |
| svc.lab01 | Missing service account ownership |

These accounts are planned test identities and have not yet been created.

## IAM Security Audit Methodology

The security assessment will follow a structured methodology consisting of eight implementation phases.

### Phase 1 - Assessment Planning

- Define assessment objectives.
- Establish assessment scope.
- Identify systems and resources.
- Review existing security policies.
- Identify applicable security controls.
- Establish assessment criteria.
- Document authorized testing procedures.

### Phase 2 - Identity and Permission Inventory

- Collect Active Directory user inventory.
- Collect security group inventory.
- Review employee employment records.
- Identify privileged accounts.
- Identify service accounts.
- Collect NTFS permissions.
- Collect SMB share permissions.
- Establish the approved access baseline.

### Phase 3 - Identity Security Assessment

- Review inactive accounts.
- Review orphaned accounts.
- Review disabled accounts.
- Identify enabled former employee accounts.
- Review privileged account assignments.
- Review service account ownership.
- Identify excessive security group memberships.
- Assess separation of duties.

### Phase 4 - Access Certification

- Compare existing access against approved access requirements.
- Review employee job responsibilities.
- Obtain simulated department manager review.
- Obtain simulated resource owner review.
- Document certification decisions.
- Identify access requiring modification or removal.
- Document approved access exceptions.

### Phase 5 - Security Risk Assessment

- Verify potential security findings.
- Collect supporting evidence.
- Evaluate security impact.
- Evaluate likelihood.
- Calculate risk scores.
- Assign severity ratings.
- Prioritize remediation activities.

### Phase 6 - Security Remediation

- Develop corrective action plans.
- Obtain simulated approval.
- Document existing configurations.
- Prepare rollback procedures.
- Remove unauthorized access.
- Correct excessive permissions.
- Update account ownership records.
- Document completed changes.

### Phase 7 - Security Validation

- Retest remediated security controls.
- Verify approved access remains functional.
- Verify unauthorized access is restricted.
- Review relevant security event logs.
- Evaluate residual risk.
- Document remediation effectiveness.
- Close resolved security findings.

### Phase 8 - Final Audit Reporting

- Consolidate assessment results.
- Document confirmed security findings.
- Summarize remediation activities.
- Document outstanding risks.
- Develop security recommendations.
- Review and sanitize supporting evidence.
- Generate the final IAM security audit report.
- Document lessons learned.

## Security Audit Workflow

```mermaid
flowchart TD
    A[Assessment Planning]
    A --> B[Identity and Permission Inventory]
    B --> C[Identity Security Assessment]
    C --> D[Access Certification]
    D --> E[Security Risk Assessment]
    E --> F[Approved Security Remediation]
    F --> G[Post-Remediation Validation]
    G --> H{Security Controls Effective}
    H -->|No| F
    H -->|Yes| I[Final Audit Reporting]
    I --> J[Lessons Learned]
```

## Proposed Access Review Policy

| Review Category | Frequency |
|---|---|
| Standard employee access | Quarterly |
| Privileged account access | Monthly |
| Service account access | Quarterly |
| Inactive account review | Monthly |
| Temporary access review | At expiration |
| Employee role changes | Upon verified role change |
| Employee termination | Upon verified termination |
| Security group membership review | Quarterly |
| Resource permission review | Quarterly |
| Security event review | Weekly |
| Risk and remediation review | Monthly |

These review frequencies are proposed educational lab policies rather than universal regulatory requirements.

## Inactive Account Assessment Procedures

The proposed account inactivity threshold is 90 days.

Assessment procedures will include:

1. Collect Active Directory user inventory.
2. Review account creation dates.
3. Review available logon attributes.
4. Identify potentially inactive accounts.
5. Compare accounts against employee records.
6. Verify business ownership and account purpose.
7. Review applicable service account exceptions.
8. Document confirmed security findings.
9. Obtain simulated remediation approval.
10. Disable accounts only when justified and approved.
11. Validate and document corrective actions.

Replicated logon attributes may not reflect the most recent authentication activity.

Accounts with missing logon information require additional investigation.

No account will be disabled or deleted solely based on automated inactivity detection.

## Orphaned Account Assessment Procedures

1. Collect Active Directory account inventory.
2. Compare account identities against approved ownership records.
3. Identify accounts without matching employee or service ownership.
4. Review account descriptions and business purpose.
5. Verify employment status where applicable.
6. Request simulated owner confirmation.
7. Assess security risks.
8. Establish ownership or recommend access removal.
9. Obtain approval before implementing changes.
10. Document assessment and validation results.

Missing ownership information is an investigation indicator, not automatic proof that an account should be removed.

## Privileged Account Assessment Procedures

1. Identify privileged Active Directory security groups.
2. Collect direct and nested group memberships.
3. Review delegated administrative permissions.
4. Review client workstation local administrator memberships.
5. Verify account ownership.
6. Review approved business justification.
7. Compare existing privileges against approved requirements.
8. Identify unauthorized or excessive privileges.
9. Obtain approval for corrective actions.
10. Validate administrative access after remediation.

### Privileged Access Review Scope

- Domain Admins
- Enterprise Admins
- Schema Admins
- Administrators
- Account Operators
- Server Operators
- Backup Operators
- Group Policy Creator Owners
- DNSAdmins
- Delegated Active Directory permissions
- Local administrator memberships

Required administrative and system accounts will be protected from unintended removal.

## Service Account Assessment Procedures

- Identify service accounts.
- Verify account ownership.
- Document business purpose.
- Review assigned privileges.
- Review group memberships.
- Review applicable password configurations.
- Identify unnecessary interactive logon permissions.
- Review service dependencies.
- Document approved exceptions.
- Evaluate managed service account alternatives.
- Obtain approval before modifying account configurations.
- Validate service functionality after remediation.

## Approved RBAC Permission Baseline

| Department | IT | HR | Finance | Operations | Sales | Management | HelpDesk | Shared |
|---|---|---|---|---|---|---|---|---|
| IT | Modify | None | None | None | None | None | None | Read |
| HR | None | Modify | None | None | None | None | None | Read |
| Finance | None | None | Modify | None | None | None | None | Read |
| Operations | None | None | None | Modify | None | None | None | Read |
| Sales | None | None | None | None | Modify | None | None | Read |
| Management | Read | Read | Read | Read | Read | Modify | Read | Modify |
| Help Desk | Read | None | None | None | None | None | Modify | Read |

This proposed access baseline is inherited from Project 03.

Management access requires simulated business justification and approval.

None indicates that access is not granted through the proposed role assignments. It does not represent an explicit deny permission.

## Access Certification Procedures

| Decision | Required Action |
|---|---|
| Certify | Retain approved access |
| Modify | Adjust access to approved requirements |
| Revoke | Remove unnecessary access after approval |
| Investigate | Obtain additional supporting information |
| Exception | Document approved exception and expiration |
| Pending | Track incomplete review |

Each certification record will include:

- Employee identity.
- Department and job role.
- Resource name.
- Existing permissions.
- Approved permissions.
- Business justification.
- Department manager review.
- Resource owner decision.
- Certification date.
- Required corrective action.
- Exception expiration date, if applicable.
- Final validation status.

## Planned Security Assessment Scenarios

| Scenario ID | Simulated Security Condition | Expected Review Action |
|---|---|---|
| AUD-001 | Inactive employee account | Verify inactivity and business requirements |
| AUD-002 | Orphaned employee account | Verify ownership and initiate approved action |
| AUD-003 | Former employee account remains enabled | Disable account after verification and approval |
| AUD-004 | Excessive security group membership | Remove unapproved membership |
| AUD-005 | Unauthorized privileged account | Review and revoke unapproved privileges |
| AUD-006 | Retained previous departmental access | Remove unnecessary permissions |
| AUD-007 | Unapproved direct NTFS permission | Review and correct permission assignment |
| AUD-008 | Excessive Full Control permission | Reduce access to approved requirements |
| AUD-009 | Separation of duties conflict | Review and resolve conflicting assignments |
| AUD-010 | Service account without documented owner | Establish ownership and review requirements |
| AUD-011 | Password never expires configuration | Review business justification and account type |
| AUD-012 | Expired temporary access | Revoke expired access |
| AUD-013 | Unapproved cross-department access | Remove unauthorized permissions |
| AUD-014 | Missing security auditing configuration | Configure appropriate auditing |
| AUD-015 | Access certification not completed | Obtain simulated resource owner review |

These scenarios are planned lab conditions, not confirmed vulnerabilities.

## Security Validation Matrix

| Test ID | Security Validation Test | Expected Result | Status |
|---|---|---|---|
| IAM-001 | Active Directory connectivity | Directory services accessible | Pending |
| IAM-002 | Employee identity inventory | Approved identities documented | Pending |
| IAM-003 | Account ownership verification | Ownership records validated | Pending |
| IAM-004 | Inactive account detection | Potentially inactive accounts identified | Pending |
| IAM-005 | Orphaned account detection | Missing ownership records identified | Pending |
| IAM-006 | Disabled account assessment | Disabled accounts reviewed | Pending |
| IAM-007 | Former employee account detection | Enabled former employee accounts identified | Pending |
| IAM-008 | Privileged account inventory | Privileged identities documented | Pending |
| IAM-009 | Nested privileged membership review | Indirect privileged access identified | Pending |
| IAM-010 | Unauthorized administrative access | Unapproved privileges identified | Pending |
| IAM-011 | Service account inventory | Service accounts documented | Pending |
| IAM-012 | Service account ownership review | Ownership requirements validated | Pending |
| IAM-013 | Password policy assessment | Applicable policies documented | Pending |
| IAM-014 | Security group membership audit | Group memberships reviewed | Pending |
| IAM-015 | Excessive group membership detection | Unapproved memberships identified | Pending |
| IAM-016 | AGDLP group nesting review | Approved nesting validated | Pending |
| IAM-017 | NTFS permission assessment | Resource permissions reviewed | Pending |
| IAM-018 | SMB permission assessment | Share permissions reviewed | Pending |
| IAM-019 | Direct user permission assessment | Unapproved direct assignments identified | Pending |
| IAM-020 | Excessive Full Control assessment | Unapproved Full Control identified | Pending |
| IAM-021 | Cross-department access review | Unauthorized access identified | Pending |
| IAM-022 | Separation of duties assessment | Conflicting assignments identified | Pending |
| IAM-023 | Temporary access expiration review | Expired access identified | Pending |
| IAM-024 | Access certification | Certification decisions documented | Pending |
| IAM-025 | Security event logging | Applicable security events collected | Pending |
| IAM-026 | Security risk assessment | Verified findings classified | Pending |
| IAM-027 | Approved remediation | Corrective actions documented | Pending |
| IAM-028 | Post-remediation authorized access | Approved access remains functional | Pending |
| IAM-029 | Post-remediation unauthorized access | Unauthorized access restricted | Pending |
| IAM-030 | Final security audit reporting | Reviewed and sanitized report generated | Pending |

## Windows Security Event Analysis

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4672 | Special privileges assigned to new logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4723 | Attempt to change account password |
| 4724 | Attempt to reset account password |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4728 | Member added to a global security group |
| 4729 | Member removed from a global security group |
| 4732 | Member added to a local security group |
| 4733 | Member removed from a local security group |
| 4738 | User account changed |
| 4740 | User account locked out |
| 4756 | Member added to a universal security group |
| 4757 | Member removed from a universal security group |
| 4767 | User account unlocked |
| 1102 | Security audit log cleared |

Event availability depends on applicable Windows audit policies and system configurations.

Security event analysis will include timestamps, affected accounts, initiating identities, relevant systems, and supporting assessment evidence.

An individual event does not automatically establish malicious activity.

## Security Risk Assessment Methodology

Risk Score = Likelihood x Impact

### Likelihood Scale

| Rating | Description |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

### Impact Scale

| Rating | Description |
|---|---|
| 1 | Negligible |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

### Risk Classification

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

### Illustrative Risk Assessment

| Simulated Finding | Likelihood | Impact | Score | Severity |
|---|---|---|---|---|
| Inactive standard user account | 3 | 3 | 9 | Medium |
| Enabled former employee account | 4 | 4 | 16 | High |
| Unauthorized Domain Admin membership | 4 | 5 | 20 | Critical |
| Excessive departmental permissions | 3 | 4 | 12 | High |
| Missing service account ownership | 3 | 3 | 9 | Medium |
| Minor documentation deficiency | 2 | 2 | 4 | Low |

These ratings are illustrative examples and do not represent actual security findings.

## Security Finding Documentation Requirements

Each confirmed security finding will include:

- Unique finding identification number.
- Finding title.
- Discovery date.
- Affected identity or resource.
- Security finding description.
- Supporting evidence.
- Applicable security control.
- Root cause, where established.
- Likelihood rating.
- Impact rating.
- Risk score.
- Severity classification.
- Recommended corrective action.
- Assigned remediation owner.
- Target completion date.
- Approval status.
- Remediation status.
- Post-remediation validation.
- Residual risk.
- Closure date.

## Security Remediation Procedures

1. Verify the identified security finding.
2. Review supporting evidence.
3. Assess likelihood and impact.
4. Assign risk severity.
5. Develop corrective action recommendations.
6. Obtain simulated approval.
7. Record existing configurations.
8. Prepare rollback procedures.
9. Implement approved corrective actions.
10. Review relevant security event logs.
11. Perform post-remediation testing.
12. Evaluate residual risk.
13. Document finding closure or outstanding actions.

Account deletion requires separate approval and consideration of retention requirements.

## Post-Remediation Validation Checklist

- [ ] Approved security changes implemented.
- [ ] Previous configurations documented.
- [ ] Unauthorized group memberships removed.
- [ ] Excessive permissions corrected.
- [ ] Approved employee access remains functional.
- [ ] Unauthorized resource access restricted.
- [ ] Required administrative access preserved.
- [ ] Service account functionality verified.
- [ ] Relevant security events reviewed.
- [ ] Security findings updated.
- [ ] Residual risk evaluated.
- [ ] Supporting evidence collected.
- [ ] Rollback requirements reviewed.
- [ ] Final validation results documented.
- [ ] Finding closure approved.

## Final IAM Security Audit Report Structure

1. Executive Summary
2. Assessment Objectives
3. Assessment Scope
4. Lab Environment
5. Security Audit Methodology
6. Identity Governance Assessment
7. Employee Identity Inventory
8. Inactive Account Assessment
9. Orphaned Account Assessment
10. Disabled Account Assessment
11. Privileged Account Assessment
12. Service Account Assessment
13. Security Group Assessment
14. Resource Permission Assessment
15. Least Privilege Assessment
16. Separation of Duties Assessment
17. Access Certification Results
18. Security Event Analysis
19. Security Risk Assessment
20. Confirmed Security Findings
21. Remediation Recommendations
22. Post-Remediation Validation
23. Outstanding Risks and Exceptions
24. Final Security Assessment
25. Lessons Learned

## Proposed Security Audit Metrics

| Metric | Calculation |
|---|---|
| Access Review Completion Rate | Completed reviews / Scheduled reviews x 100 |
| Access Certification Rate | Certified access records / Reviewed access records x 100 |
| Inactive Account Rate | Confirmed inactive accounts / In-scope accounts x 100 |
| Orphaned Account Rate | Confirmed orphaned accounts / In-scope accounts x 100 |
| Excessive Access Rate | Accounts with excessive access / Reviewed accounts x 100 |
| Remediation Completion Rate | Closed findings / Confirmed findings x 100 |
| Validation Pass Rate | Passed tests / Executed tests x 100 |
| Privileged Account Review Rate | Reviewed privileged accounts / In-scope privileged accounts x 100 |

Metrics will be calculated using actual assessment results.

A metric with a zero denominator will be reported as not applicable.

## Security Framework Alignment

This educational project explores security practices associated with:

### NIST Cybersecurity Framework 2.0

- Govern
- Identify
- Protect
- Detect
- Respond
- Recover

### NIST SP 800-53

- AC-2: Account Management
- AC-3: Access Enforcement
- AC-5: Separation of Duties
- AC-6: Least Privilege
- IA-4: Identifier Management
- IA-5: Authenticator Management
- AU-2: Event Logging
- AU-6: Audit Record Review, Analysis, and Reporting
- AU-9: Protection of Audit Information
- CA-2: Control Assessments
- CA-5: Plan of Action and Milestones
- CA-7: Continuous Monitoring
- RA-3: Risk Assessment
- CM-3: Configuration Change Control

### CIS Critical Security Controls

- Control 5: Account Management
- Control 6: Access Control Management
- Control 8: Audit Log Management

### Zero Trust Principles

- Verify explicitly.
- Enforce least privilege.
- Assume breach.
- Continuously evaluate access requirements.

This project does not represent formal compliance certification.

## Skills Being Developed

- Identity and Access Management
- Identity Governance and Administration
- Governance, Risk, and Compliance
- Active Directory security auditing
- Identity lifecycle management
- Access certification
- Privileged account assessment
- Service account governance
- Security group auditing
- Resource permission assessment
- Least privilege assessment
- Separation of duties
- PowerShell automation
- Windows security event analysis
- Security risk assessment
- Security remediation
- Security control validation
- Change management
- Technical documentation
- Executive security reporting

## Security and Privacy

All security assessments will be conducted within an authorized and isolated virtual lab environment.

All employee identities, organizational records, business resources, and security scenarios are fictional.

The following information will not be published:

- Passwords
- Authentication credentials
- Authentication tokens
- Private cryptographic keys
- Product activation keys
- Real employee information
- Sensitive personal information
- Confidential organizational records

Original audit records will be retained securely.

All public evidence and documentation will be reviewed and sanitized before publication.

## Documentation Progress

| Category | Planned | Completed |
|---|---|---|
| Project planning and governance | 4 | 0 |
| Identity and account assessments | 6 | 0 |
| Access and permission assessments | 4 | 0 |
| Access certification and event analysis | 2 | 0 |
| Risk assessment and remediation | 3 | 0 |
| Final security audit reporting | 1 | 0 |
| Total | 20 | 0 |

## References

- [Microsoft Active Directory PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-30 Risk Assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - Technical documentation requirements have been established.

Individual technical documents, security assessment results, remediation records, and final audit reports will be developed during hands-on implementation.

## Navigation

- [Return to Project 4](../README.md)
- [IAM Security Audit Architecture](../architecture/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Identify the risk. Document the findings. Validate the controls.**
