# IAM Access Review and Security Audit Templates

## Overview

This folder contains the planned reusable identity governance, access certification, security assessment, risk management, remediation, and audit reporting templates for my IAM Access Review and Security Audit project.

These templates will support standardized security assessment procedures, consistent documentation, administrative accountability, and repeatable identity governance operations within a simulated enterprise Active Directory environment.

## Template Objectives

- Standardize identity governance documentation.
- Establish approved employee identity inventories.
- Document service account ownership.
- Establish approved security group memberships.
- Maintain resource permission baselines.
- Support periodic access certification.
- Standardize privileged access reviews.
- Document inactive account assessments.
- Document orphaned account assessments.
- Identify separation of duties conflicts.
- Track temporary access assignments.
- Document approved security exceptions.
- Standardize security finding documentation.
- Assess identity-related security risks.
- Track approved remediation activities.
- Support change management procedures.
- Document post-remediation validation.
- Maintain security evidence accountability.
- Generate executive security audit reports.
- Support repeatable IAM governance operations.

## Planned Governance Templates

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | EmployeeIdentityInventory.csv | Approved employee identity baseline | Pending |
| 02 | ServiceAccountInventory.csv | Approved service account ownership records | Pending |
| 03 | ApprovedGroupMemberships.csv | Authorized security group assignments | Pending |
| 04 | RBACPermissionMatrix.csv | Approved resource access requirements | Pending |
| 05 | SeparationOfDutiesMatrix.csv | Approved conflicting access rules | Pending |
| 06 | TemporaryAccessRegister.csv | Temporary access and expiration records | Pending |
| 07 | AccessExceptionRegister.csv | Approved security exceptions | Pending |
| 08 | ApprovedRemediationActions.csv | Authorized corrective actions | Pending |
| 09 | AccessReviewChecklist.md | Periodic access review checklist | Pending |
| 10 | AccessCertificationForm.md | Employee access certification form | Pending |
| 11 | PrivilegedAccessReviewForm.md | Administrative access review form | Pending |
| 12 | InactiveAccountReviewForm.md | Inactive account assessment form | Pending |
| 13 | OrphanedAccountReviewForm.md | Account ownership assessment form | Pending |
| 14 | SecurityFindingTemplate.md | Security finding documentation | Pending |
| 15 | RiskAssessmentTemplate.csv | Security risk assessment register | Pending |
| 16 | RemediationTrackingTemplate.csv | Corrective action tracking register | Pending |
| 17 | ChangeManagementForm.md | Security configuration change approval | Pending |
| 18 | PostRemediationValidationChecklist.md | Security control validation checklist | Pending |
| 19 | EvidenceCollectionRegister.csv | Security evidence inventory and integrity tracking | Pending |
| 20 | ExecutiveAuditReportTemplate.md | Executive IAM security audit report | Pending |

The first eight templates will provide approved baseline input files for the planned PowerShell automation scripts.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Network | 192.168.75.0/24 |
| Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.75.10 |
| Client Workstation | CL01 |
| Client IP Address | 192.168.75.20 |
| DNS Server | 192.168.75.10 |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Automation Platform | Windows PowerShell 5.1 |
| Directory Services | Active Directory Domain Services |
| File System | NTFS |
| File Sharing | SMB |

## Identity Governance Template Architecture

```mermaid
flowchart TD
    A[Approved Identity Records]
    A --> B[Employee Identity Inventory]
    A --> C[Service Account Inventory]
    B --> D[Approved Group Memberships]
    C --> D
    D --> E[RBAC Permission Matrix]
    E --> F[Access Review Checklist]
    F --> G[Access Certification]
    G --> H[Security Findings]
    H --> I[Risk Assessment]
    I --> J[Remediation Approval]
    J --> K[Change Management]
    K --> L[Post-Remediation Validation]
    L --> M[Evidence Collection]
    M --> N[Executive Audit Report]
```

## Template 01 - Employee Identity Inventory

### Proposed Data Fields

- EmployeeID
- EmployeeName
- SamAccountName
- Department
- JobTitle
- EmploymentStatus
- DepartmentManager
- AccountOwner
- ApprovedSecurityGroup
- ReviewStatus

### Fictional Employee Baseline

| Employee ID | Employee Name | Username | Department | Job Role | Approved Group |
|---|---|---|---|---|---|
| EMP001 | James Carter | jcarter | IT | Systems Administrator | SG-IT |
| EMP002 | Sarah Mitchell | smitchell | HR | HR Specialist | SG-HR |
| EMP003 | Michael Brooks | mbrooks | Finance | Financial Analyst | SG-Finance |
| EMP004 | Jessica Morgan | jmorgan | Operations | Operations Specialist | SG-Operations |
| EMP005 | David Wilson | dwilson | Sales | Sales Representative | SG-Sales |
| EMP006 | Ashley Parker | aparker | Management | Department Manager | SG-Management |
| EMP007 | Robert Davis | rdavis | Help Desk | IT Support Specialist | SG-HelpDesk |

All employee identities are fictional.

Employment status, account ownership, and approval records will be established during implementation.

## Template 02 - Service Account Inventory

### Proposed Data Fields

- AccountName
- AccountType
- AccountOwner
- BusinessPurpose
- AssociatedService
- AssignedPrivileges
- InteractiveLogonRequired
- PasswordManagementMethod
- ReviewFrequency
- LastReviewDate
- ApprovalStatus
- ExceptionReference

Service account ownership and business requirements must be verified before modifying account configurations.

## Template 03 - Approved Group Memberships

| Username | Approved Departmental Group |
|---|---|
| jcarter | SG-IT |
| smitchell | SG-HR |
| mbrooks | SG-Finance |
| jmorgan | SG-Operations |
| dwilson | SG-Sales |
| aparker | SG-Management |
| rdavis | SG-HelpDesk |

This table represents proposed departmental group assignments.

Required default groups, administrative assignments, nested memberships, and approved exceptions will be documented separately.

## Template 04 - RBAC Permission Matrix

| Department | IT | HR | Finance | Operations | Sales | Management | HelpDesk | Shared |
|---|---|---|---|---|---|---|---|---|
| IT | Modify | None | None | None | None | None | None | Read |
| HR | None | Modify | None | None | None | None | None | Read |
| Finance | None | None | Modify | None | None | None | None | Read |
| Operations | None | None | None | Modify | None | None | None | Read |
| Sales | None | None | None | None | Modify | None | None | Read |
| Management | Read | Read | Read | Read | Read | Modify | Read | Modify |
| Help Desk | Read | None | None | None | None | None | Modify | Read |

This proposed permission baseline is inherited from Project 03.

Management access requires simulated business justification and approval.

None indicates that access is not granted through the proposed role assignments. It does not represent an explicit deny permission.

## Template 05 - Separation of Duties Matrix

| Rule ID | Role or Responsibility A | Role or Responsibility B | Review Requirement |
|---|---|---|---|
| SOD-001 | HR employee record modification | Finance payment approval | Investigate conflicting responsibilities |
| SOD-002 | Access request submission | Approval of the same request | Require independent approval |
| SOD-003 | Security remediation execution | Independent validation of the same change | Require independent validation |
| SOD-004 | Privileged access administration | Independent privileged access auditing | Require independent review |
| SOD-005 | Risk assessment preparation | Acceptance of the same residual risk | Require authorized risk owner approval |
| SOD-006 | Employee account creation | Approval of the same account request | Require independent approval |

These are proposed fictional business rules.

Potential conflicts require verification of actual responsibilities, effective permissions, and approved exceptions.

All independent approval roles are simulated within this educational lab.

## Template 06 - Temporary Access Register

### Proposed Data Fields

- RequestID
- SamAccountName
- Department
- Resource
- RequestedPermission
- BusinessJustification
- Approver
- ApprovalDate
- AccessStartDate
- AccessExpirationDate
- RevocationDate
- ValidationStatus
- RequestStatus

### Temporary Access Requirements

- Document the business justification.
- Obtain simulated resource owner approval.
- Establish an expiration date.
- Grant only approved permissions.
- Review access at expiration.
- Revoke expired access.
- Validate access removal.
- Retain supporting documentation.

## Template 07 - Access Exception Register

### Proposed Data Fields

- ExceptionID
- SamAccountName
- Resource
- PolicyRequirement
- RequestedException
- BusinessJustification
- RiskSeverity
- CompensatingControl
- RiskOwner
- ApprovalDate
- ExpirationDate
- ReviewDate
- ExceptionStatus

Exceptions must be documented, approved, time-limited where appropriate, and periodically reviewed.

## Template 08 - Approved Remediation Actions

### Proposed Data Fields

- RemediationID
- FindingID
- TargetDomain
- TargetAccount
- TargetResource
- ApprovedAction
- BusinessJustification
- ApprovalReference
- ApprovedBy
- ApprovalDate
- ScheduledDate
- RollbackPlan
- ValidationRequirement
- ActionStatus

Only verified and approved corrective actions will be eligible for automated execution.

Missing or invalid approval records will prevent remediation execution.

## Template 09 - Access Review Checklist

### Assessment Preparation

- [ ] Define assessment scope.
- [ ] Identify systems and resources.
- [ ] Establish approved access baselines.
- [ ] Verify employee ownership records.
- [ ] Identify department managers.
- [ ] Identify resource owners.

### Identity Assessment

- [ ] Review employee accounts.
- [ ] Review potentially inactive accounts.
- [ ] Review accounts without ownership records.
- [ ] Review disabled accounts.
- [ ] Review former employee accounts.
- [ ] Review privileged accounts.
- [ ] Review service accounts.

### Permission Assessment

- [ ] Review security group memberships.
- [ ] Review nested group memberships.
- [ ] Review NTFS permissions.
- [ ] Review SMB permissions.
- [ ] Identify excessive access.
- [ ] Review separation of duties.
- [ ] Review temporary access.
- [ ] Review approved exceptions.

### Certification and Reporting

- [ ] Obtain simulated manager review.
- [ ] Obtain simulated resource owner decisions.
- [ ] Document access certification results.
- [ ] Verify potential security findings.
- [ ] Assess security risks.
- [ ] Document remediation recommendations.
- [ ] Validate completed corrective actions.
- [ ] Generate final audit report.

## Template 10 - Access Certification Form

```text
ACCESS CERTIFICATION FORM

Certification ID:
Review Period:
Employee ID:
Employee Name:
Username:
Department:
Job Role:
Resource:
Existing Access:
Approved Access:
Business Justification:
Department Manager:
Resource Owner:
Review Date:

Certification Decision:
[ ] Certify
[ ] Modify
[ ] Revoke
[ ] Investigate
[ ] Exception
[ ] Pending

Required Corrective Action:
Exception Expiration:
Reviewer Comments:
Remediation Reference:
Validation Status:
Final Approval:
```

## Template 11 - Privileged Access Review Form

```text
PRIVILEGED ACCESS REVIEW FORM

Review ID:
Account Name:
Account Owner:
Account Type:
Privileged Group:
Membership Type:
Membership Path:
Delegated Permissions:
Business Justification:
Approval Reference:
Last Review Date:
Next Review Date:

Review Decision:
[ ] Retain
[ ] Modify
[ ] Revoke
[ ] Investigate

Risk Severity:
Recommended Action:
Reviewer:
Approver:
Validation Result:
Additional Notes:
```

Privileged access reviews will include direct memberships, nested memberships, delegated administrative permissions, and applicable local administrator memberships.

## Template 12 - Inactive Account Review Form

```text
INACTIVE ACCOUNT REVIEW FORM

Review ID:
Username:
Employee ID:
Account Owner:
Account Creation Date:
Last Recorded Logon:
Estimated Days Inactive:
Account Enabled:
Employment Status:
Business Purpose:
Supporting Authentication Evidence:
Approved Exception:

Review Decision:
[ ] Retain
[ ] Disable After Approval
[ ] Investigate
[ ] Approved Exception

Risk Severity:
Business Justification:
Reviewer:
Approval Reference:
Corrective Action:
Validation Result:
```

The proposed inactivity threshold is 90 days.

Replicated logon attributes may not reflect the most recent authentication activity.

Missing logon information requires additional investigation.

No account will be disabled or deleted solely based on automated inactivity detection.

## Template 13 - Orphaned Account Review Form

```text
ORPHANED ACCOUNT REVIEW FORM

Review ID:
Username:
Account Type:
Account Enabled:
Department:
Recorded Owner:
Approved Ownership Record:
Employment Status:
Business Purpose:
Supporting Evidence:

Review Decision:
[ ] Ownership Confirmed
[ ] Assign Approved Owner
[ ] Recommend Access Removal
[ ] Investigate Further

Risk Severity:
Recommended Action:
Reviewer:
Approver:
Approval Reference:
Validation Result:
```

Missing ownership information is an investigation indicator rather than automatic proof that an account should be removed.

## Template 14 - Security Finding Template

```text
SECURITY FINDING RECORD

Finding ID:
Finding Title:
Discovery Date:
Assessment Scenario:
Affected Account:
Affected Resource:
Finding Description:
Expected Configuration:
Observed Configuration:
Supporting Evidence:
Applicable Security Control:
Root Cause:
Likelihood:
Impact:
Risk Score:
Risk Severity:
Recommended Corrective Action:
Remediation Owner:
Target Completion Date:
Approval Reference:
Finding Status:
Validation Result:
Residual Risk:
Closure Date:
Reviewer:
```

## Template 15 - Risk Assessment Template

### Proposed Data Fields

- FindingID
- FindingTitle
- AffectedAsset
- ThreatDescription
- SecurityWeakness
- ExistingControls
- Likelihood
- Impact
- RiskScore
- Severity
- RiskTreatment
- RiskOwner
- TargetDate
- ResidualLikelihood
- ResidualImpact
- ResidualRiskScore
- AssessmentStatus

### Risk Assessment Methodology

Risk Score = Likelihood x Impact

| Likelihood Rating | Description |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

| Impact Rating | Description |
|---|---|
| 1 | Negligible |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

### Risk Classification Matrix

| Likelihood / Impact | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 | 5 | 10 | 15 | 20 | 25 |
| 4 | 4 | 8 | 12 | 16 | 20 |
| 3 | 3 | 6 | 9 | 12 | 15 |
| 2 | 2 | 4 | 6 | 8 | 10 |
| 1 | 1 | 2 | 3 | 4 | 5 |

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

### Risk Treatment Options

- Mitigate
- Avoid
- Transfer
- Accept

This risk scoring methodology is a simplified educational assessment model.

## Template 16 - Remediation Tracking Template

### Proposed Data Fields

- RemediationID
- FindingID
- FindingTitle
- RiskSeverity
- ApprovedCorrectiveAction
- RemediationOwner
- ApprovalReference
- PreviousConfiguration
- TargetCompletionDate
- ImplementationDate
- RollbackPlan
- ValidationResult
- ResidualRisk
- ClosureDate
- RemediationStatus

### Remediation Status Definitions

| Status | Description |
|---|---|
| Pending Approval | Corrective action requires approval |
| Approved | Corrective action authorized |
| In Progress | Corrective action underway |
| Pending Validation | Corrective action requires retesting |
| Closed | Corrective action validated |
| Deferred | Corrective action postponed with justification |
| Accepted | Residual risk formally accepted |
| Rolled Back | Previous configuration restored |

## Template 17 - Change Management Form

```text
SECURITY CHANGE MANAGEMENT FORM

Change ID:
Associated Finding ID:
Requested By:
Request Date:
Affected System:
Affected Account:
Affected Resource:
Change Description:
Business Justification:
Security Impact:
Risk Severity:
Previous Configuration:
Proposed Configuration:
Implementation Plan:
Scheduled Implementation Date:
Configuration Backup:
Rollback Plan:
Validation Plan:

Approval Decision:
[ ] Approved
[ ] Rejected
[ ] Additional Review Required

Approver:
Approval Date:
Implementation Result:
Post-Change Validation:
Change Status:
Closure Date:
```

All configuration changes require appropriate simulated authorization.

## Template 18 - Post-Remediation Validation Checklist

- [ ] Verified security finding documented.
- [ ] Corrective action approved.
- [ ] Previous configuration recorded.
- [ ] Rollback procedure documented.
- [ ] Approved corrective action implemented.
- [ ] Unauthorized group membership removed.
- [ ] Excessive resource permissions corrected.
- [ ] Approved employee access remains functional.
- [ ] Unauthorized resource access restricted.
- [ ] Required administrative access preserved.
- [ ] Required service functionality verified.
- [ ] Relevant Windows security events reviewed.
- [ ] Updated authentication sessions established where required.
- [ ] Before-and-after evidence collected.
- [ ] Actual validation results documented.
- [ ] Residual risk assessed.
- [ ] Outstanding exceptions documented.
- [ ] Finding closure approved.

Only applicable checklist items will be evaluated for each corrective action.

## Template 19 - Evidence Collection Register

### Proposed Data Fields

- EvidenceID
- Filename
- EvidenceType
- CollectionDate
- CollectionTime
- TimeZone
- SourceSystem
- CollectionMethod
- AssessmentScenario
- ValidationTestID
- FindingID
- ExpectedResult
- ActualResult
- VerificationStatus
- SHA256Hash
- SanitizationStatus
- Reviewer
- Notes

### Evidence Integrity Requirements

- Preserve original evidence.
- Record the evidence source.
- Record collection timestamps.
- Document collection procedures.
- Calculate SHA-256 hashes where appropriate.
- Protect original evidence from unauthorized modification.
- Maintain separate sanitized public copies.
- Record modifications to public evidence.
- Review evidence before publication.

## Template 20 - Executive Audit Report Template

### 1. Executive Summary

Provide a concise overview of the security assessment, major findings, overall risk posture, and recommended corrective actions.

### 2. Assessment Objectives

Document the purpose of the IAM access review and security audit.

### 3. Assessment Scope

Identify the systems, accounts, resources, and security controls included in the assessment.

### 4. Lab Environment

Document the authorized virtual lab infrastructure.

### 5. Assessment Methodology

Describe identity inventories, permission assessments, access certification, risk assessment, and security validation procedures.

### 6. Identity Governance Assessment

Summarize employee identities, account ownership, lifecycle management, and service account governance.

### 7. Access Certification Results

Document completed reviews, certified access, revoked access, pending decisions, and approved exceptions.

### 8. Privileged Access Assessment

Summarize administrative account reviews and verified privileged access findings.

### 9. Security Findings

Document confirmed findings, supporting evidence, affected resources, and applicable security controls.

### 10. Risk Assessment

Summarize risk classifications and remediation priorities.

### 11. Security Remediation

Document approved corrective actions and implementation results.

### 12. Post-Remediation Validation

Summarize security retesting and corrective action effectiveness.

### 13. Outstanding Risks and Exceptions

Document unresolved findings, accepted risks, and approved exceptions.

### 14. Security Audit Metrics

Report calculated assessment and remediation metrics.

### 15. Recommendations

Provide actionable recommendations for improving identity governance and access security.

### 16. Conclusion

Summarize the overall assessment results and lessons learned.

### 17. Supporting Evidence

Reference relevant screenshots, CSV reports, validation records, and security event evidence.

## Proposed Access Review Schedule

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

These frequencies represent proposed educational lab policies.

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

## Template Validation Checklist

- [ ] Template purpose documented.
- [ ] Required data fields established.
- [ ] Naming conventions verified.
- [ ] Input data formats validated.
- [ ] Fictional identities verified.
- [ ] Approved access baselines documented.
- [ ] Approval requirements established.
- [ ] Security exceptions documented.
- [ ] Risk scoring methodology verified.
- [ ] Remediation requirements documented.
- [ ] Validation requirements established.
- [ ] PowerShell input compatibility tested.
- [ ] Sensitive information excluded.
- [ ] Template version documented.
- [ ] Final template reviewed.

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
- Security policy development
- Access governance
- Access certification
- Privileged access governance
- Identity lifecycle management
- Security control assessment
- Least privilege assessment
- Separation of duties
- Security risk management
- Security finding documentation
- Security remediation planning
- Change management
- PowerShell automation
- Structured data management
- Security evidence management
- Executive security reporting
- Technical documentation

## Security and Privacy

All templates are intended for an authorized and isolated educational lab environment.

All employee identities, organizational records, business resources, and security scenarios are fictional.

The following information will not be embedded in templates or published:

- Passwords
- Authentication credentials
- Authentication tokens
- Private cryptographic keys
- Product activation keys
- Real employee information
- Sensitive personal information
- Confidential organizational records

All completed templates and public assessment records will be reviewed and sanitized before publication.

## Template Development Progress

| Category | Planned | Completed |
|---|---|---|
| Identity and access baseline templates | 5 | 0 |
| Temporary access, exceptions, and approvals | 3 | 0 |
| Access review and certification forms | 5 | 0 |
| Security findings, risk, and remediation | 3 | 0 |
| Change management and validation | 2 | 0 |
| Evidence management and executive reporting | 2 | 0 |
| Total | 20 | 0 |

## References

- [Microsoft Active Directory PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-30 Risk Assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - Reusable IAM governance template requirements have been established.

Individual template files will be created, tested, validated, and uploaded during hands-on implementation.

The examples in this README represent proposed documentation structures rather than completed security assessments or approved production policies.

## Navigation

- [Return to Project 4](../README.md)
- [IAM Security Audit Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Implementation Screenshots](../screenshots/README.md)
- [PowerShell Automation Scripts](../scripts/README.md)
- [Security Audit Evidence](../evidence/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Standardize the process. Govern the access. Strengthen the security.**
