# IAM Access Review and Security Audit Evidence

## Overview

This folder contains the planned security assessment evidence, identity inventories, access certification records, security findings, risk assessments, remediation records, and final audit reports for my IAM Access Review and Security Audit project.

The evidence will demonstrate the effectiveness of identity governance, access management, least privilege, security auditing, and security remediation within a simulated enterprise Active Directory environment.

All evidence will be collected, validated, documented, and sanitized before publication.

## Evidence Collection Objectives

- Document Active Directory identity inventories.
- Demonstrate inactive account detection.
- Demonstrate orphaned account detection.
- Document disabled employee accounts.
- Assess privileged account assignments.
- Review service account ownership.
- Document security group memberships.
- Identify excessive access permissions.
- Assess password policy configurations.
- Review NTFS and SMB permissions.
- Evaluate separation of duties.
- Document access certification decisions.
- Analyze Windows security events.
- Document verified security findings.
- Assess identity-related security risks.
- Track approved security remediation.
- Validate corrective actions.
- Produce professional IAM security audit reports.
- Maintain administrative accountability.

## Planned Security Evidence Files

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | ADUserInventory.csv | Active Directory user inventory | Pending |
| 02 | InactiveAccountReport.csv | Potentially inactive account assessment | Pending |
| 03 | OrphanedAccountReport.csv | Account ownership assessment | Pending |
| 04 | DisabledAccountReport.csv | Disabled account inventory | Pending |
| 05 | PrivilegedAccountInventory.csv | Privileged account assessment | Pending |
| 06 | SecurityGroupAudit.csv | Security group membership audit | Pending |
| 07 | ExcessivePermissions.csv | Potential excessive access findings | Pending |
| 08 | ServiceAccountAudit.csv | Service account security assessment | Pending |
| 09 | PasswordPolicyAudit.csv | Password policy assessment | Pending |
| 10 | NTFSPermissionAudit.csv | NTFS permission assessment | Pending |
| 11 | SMBPermissionAudit.csv | SMB permission assessment | Pending |
| 12 | SeparationOfDutiesReview.csv | Potential conflicting access assignments | Pending |
| 13 | SecurityEventLogs.csv | Relevant Windows security event records | Pending |
| 14 | AccessCertificationResults.csv | Access certification decisions | Pending |
| 15 | SecurityFindingsRegister.csv | Verified security findings and risk ratings | Pending |
| 16 | RemediationTracking.csv | Approved corrective actions and validation | Pending |
| 17 | RiskSummary.csv | Security risk classification summary | Pending |
| 18 | FinalIAMAuditReport.md | Consolidated IAM security audit report | Pending |

These files represent planned deliverables rather than completed assessment results.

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
| Security Monitoring | Windows Event Viewer |

## Security Evidence Collection Architecture

```mermaid
flowchart TD
    A[Active Directory Environment]
    A --> B[Identity Inventory]
    A --> C[Security Group Inventory]
    A --> D[Privileged Account Inventory]
    E[NTFS and SMB Resources] --> F[Permission Audit]
    G[Windows Security Logs] --> H[Security Event Collection]
    B --> I[PowerShell Evidence Collection]
    C --> I
    D --> I
    F --> I
    H --> I
    I --> J[Evidence Verification]
    J --> K[Access Certification]
    K --> L[Security Findings Register]
    L --> M[Risk Assessment]
    M --> N[Approved Remediation]
    N --> O[Post-Remediation Validation]
    O --> P[Evidence Sanitization]
    P --> Q[Final IAM Security Audit Report]
```

## Fictional Employee Identity Inventory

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

## Security Evidence Sources

| Evidence Source | Information Collected |
|---|---|
| Active Directory Users | Account status, ownership, and logon attributes |
| Active Directory Groups | Direct and nested security group memberships |
| HR Employee Inventory | Employment status and departmental assignments |
| Service Account Inventory | Service account ownership and business purpose |
| Approved RBAC Matrix | Authorized resource access requirements |
| NTFS Access Control Lists | File and folder permissions |
| SMB Share Permissions | Network share permissions |
| Windows Security Logs | Authentication and account management events |
| Group Policy | Password and security auditing configurations |
| Access Certification Records | Resource owner access decisions |
| Remediation Records | Approved changes and corrective actions |
| Validation Results | Security control effectiveness |

## Evidence File Specifications

### ADUserInventory.csv

Planned data fields:

- EmployeeID
- Name
- SamAccountName
- Department
- JobTitle
- Enabled
- AccountCreated
- LastLogonDate
- PasswordLastSet
- AccountOwner
- ReviewStatus

### InactiveAccountReport.csv

Planned data fields:

- SamAccountName
- AccountCreated
- LastLogonDate
- EstimatedDaysInactive
- Enabled
- AccountOwner
- BusinessJustification
- VerificationStatus
- RecommendedAction

The proposed inactivity threshold is 90 days.

Missing or replicated logon information requires additional investigation.

### OrphanedAccountReport.csv

Planned data fields:

- SamAccountName
- AccountType
- Department
- Enabled
- OwnershipRecord
- BusinessPurpose
- VerificationStatus
- RiskSeverity
- RecommendedAction

Missing ownership records are investigation indicators rather than automatic proof that an account should be removed.

### DisabledAccountReport.csv

Planned data fields:

- SamAccountName
- EmployeeID
- Department
- Enabled
- EmploymentStatus
- DisableDate
- RemainingGroupMemberships
- RetentionRequirement
- ReviewStatus

Disable dates will be obtained from available account management events or approved change records where possible.

### PrivilegedAccountInventory.csv

Planned data fields:

- SamAccountName
- PrivilegedGroup
- MembershipType
- MembershipPath
- AccountOwner
- BusinessJustification
- ApprovalStatus
- RiskSeverity
- ReviewDecision

### SecurityGroupAudit.csv

Planned data fields:

- GroupName
- GroupScope
- GroupCategory
- MemberName
- MemberType
- MembershipType
- ApprovedMembership
- ReviewStatus

### ExcessivePermissions.csv

Planned data fields:

- FindingID
- SamAccountName
- Resource
- ExistingPermission
- ApprovedPermission
- PermissionSource
- ExceptionStatus
- VerificationStatus
- RiskSeverity
- RecommendedAction

### ServiceAccountAudit.csv

Planned data fields:

- AccountName
- AccountType
- AccountOwner
- BusinessPurpose
- Enabled
- PasswordNeverExpires
- PrivilegedMemberships
- ServiceDependencies
- ExceptionStatus
- ReviewDecision

### PasswordPolicyAudit.csv

Planned data fields:

- PolicyName
- PolicyType
- MinimumPasswordLength
- PasswordHistoryCount
- ComplexityEnabled
- MaximumPasswordAge
- MinimumPasswordAge
- LockoutThreshold
- LockoutDuration
- AssessmentStatus

Policy assessment will consider applicable organizational requirements and account types.

### NTFSPermissionAudit.csv

Planned data fields:

- ResourcePath
- IdentityReference
- FileSystemRights
- AccessControlType
- IsInherited
- ApprovedPermission
- VerificationStatus
- RecommendedAction

### SMBPermissionAudit.csv

Planned data fields:

- ShareName
- SharePath
- AccountName
- AccessRight
- AccessControlType
- ApprovedPermission
- VerificationStatus
- RecommendedAction

Effective network resource access will be evaluated using both SMB share permissions and NTFS permissions.

### SeparationOfDutiesReview.csv

Planned data fields:

- SamAccountName
- Department
- AssignedRole
- ConflictingRole
- ConflictRule
- BusinessJustification
- ExceptionStatus
- RiskSeverity
- RecommendedAction

### SecurityEventLogs.csv

Planned data fields:

- EventRecordID
- EventID
- TimeCreated
- ComputerName
- SubjectAccount
- TargetAccount
- EventDescription
- AssociatedFinding
- ReviewStatus

### AccessCertificationResults.csv

Planned data fields:

- CertificationID
- EmployeeID
- SamAccountName
- Department
- Resource
- ExistingAccess
- ApprovedAccess
- BusinessJustification
- DepartmentManager
- ResourceOwner
- CertificationDecision
- ReviewDate
- ExceptionExpiration
- RemediationRequired
- ValidationStatus

### SecurityFindingsRegister.csv

Planned data fields:

- FindingID
- FindingTitle
- DiscoveryDate
- AffectedAccount
- AffectedResource
- FindingDescription
- EvidenceReference
- SecurityControl
- Likelihood
- Impact
- RiskScore
- Severity
- RecommendedAction
- RemediationOwner
- TargetDate
- FindingStatus

### RemediationTracking.csv

Planned data fields:

- RemediationID
- FindingID
- ApprovedAction
- ApprovalReference
- RemediationOwner
- PreviousConfiguration
- ImplementationDate
- RollbackPlan
- ValidationResult
- ResidualRisk
- ClosureDate
- RemediationStatus

### RiskSummary.csv

Planned data fields:

- Severity
- TotalFindings
- OpenFindings
- InProgressFindings
- ClosedFindings
- AcceptedFindings

### FinalIAMAuditReport.md

The final report will include:

- Executive summary.
- Assessment objectives and scope.
- Lab environment.
- Security assessment methodology.
- Identity governance assessment.
- Access certification results.
- Confirmed security findings.
- Risk assessment results.
- Remediation activities.
- Post-remediation validation.
- Outstanding risks and exceptions.
- Security recommendations.
- Lessons learned.
- Supporting evidence references.

## Planned Security Assessment Scenarios

| Scenario ID | Simulated Security Condition | Primary Evidence |
|---|---|---|
| AUD-001 | Inactive employee account | InactiveAccountReport.csv |
| AUD-002 | Orphaned employee account | OrphanedAccountReport.csv |
| AUD-003 | Former employee account remains enabled | ADUserInventory.csv |
| AUD-004 | Excessive security group membership | ExcessivePermissions.csv |
| AUD-005 | Unauthorized privileged account | PrivilegedAccountInventory.csv |
| AUD-006 | Retained previous departmental access | SecurityGroupAudit.csv |
| AUD-007 | Unapproved direct NTFS permission | NTFSPermissionAudit.csv |
| AUD-008 | Excessive Full Control permission | NTFSPermissionAudit.csv |
| AUD-009 | Separation of duties conflict | SeparationOfDutiesReview.csv |
| AUD-010 | Service account without documented owner | ServiceAccountAudit.csv |
| AUD-011 | Password never expires configuration | ServiceAccountAudit.csv or ADUserInventory.csv |
| AUD-012 | Expired temporary access | ExcessivePermissions.csv |
| AUD-013 | Unapproved cross-department access | ExcessivePermissions.csv |
| AUD-014 | Missing security auditing configuration | SecurityEventLogs.csv and audit policy evidence |
| AUD-015 | Access certification not completed | AccessCertificationResults.csv |

Additional supporting evidence may be required to confirm each finding.

The absence of an expected security event does not independently prove that auditing is disabled.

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

This proposed permission baseline is inherited from Project 03.

Management access requires simulated business justification and approval.

None indicates that access is not granted through the proposed role assignments. It does not represent an explicit deny permission.

## Access Certification Decisions

| Decision | Description |
|---|---|
| Certify | Existing access remains appropriate |
| Modify | Existing access requires adjustment |
| Revoke | Existing access is no longer required |
| Investigate | Additional information is required |
| Exception | Documented and approved temporary exception |
| Pending | Access review has not been completed |

## Security Risk Assessment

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

## Illustrative Security Findings Register

| Example ID | Simulated Finding | Likelihood | Impact | Score | Severity | Status |
|---|---|---|---|---|---|---|
| EX-001 | Inactive standard user account | 3 | 3 | 9 | Medium | Planned |
| EX-002 | Missing account ownership | 3 | 3 | 9 | Medium | Planned |
| EX-003 | Enabled former employee account | 4 | 4 | 16 | High | Planned |
| EX-004 | Excessive departmental permissions | 3 | 4 | 12 | High | Planned |
| EX-005 | Unauthorized Domain Admin membership | 4 | 5 | 20 | Critical | Planned |
| EX-006 | Retained previous departmental access | 3 | 4 | 12 | High | Planned |
| EX-007 | Separation of duties conflict | 3 | 4 | 12 | High | Planned |
| EX-008 | Missing service account ownership | 3 | 3 | 9 | Medium | Planned |
| EX-009 | Expired temporary access | 3 | 3 | 9 | Medium | Planned |
| EX-010 | Minor documentation deficiency | 2 | 2 | 4 | Low | Planned |

These are illustrative risk ratings for proposed lab scenarios.

They do not represent confirmed findings or completed security assessments.

## Security Finding Status Definitions

| Status | Description |
|---|---|
| Potential | Finding requires verification |
| Open | Finding has been verified |
| In Progress | Approved remediation is underway |
| Pending Validation | Corrective action requires retesting |
| Closed | Corrective action has been validated |
| Accepted | Residual risk has been formally accepted |
| False Positive | Investigation determined the finding was not valid |

## Windows Security Event Evidence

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

Event availability depends on applicable audit policies and system configurations.

Security events will be correlated with relevant account activities and approved changes.

An individual security event does not automatically establish malicious activity.

Security logs will not be cleared solely to generate portfolio evidence.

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

## Security Remediation Evidence

| Security Condition | Before Remediation | Expected After Remediation |
|---|---|---|
| Inactive account | Verified inactivity and business review | Approved account status |
| Orphaned account | Missing ownership documentation | Ownership established or approved access removal |
| Former employee account | Account remains enabled | Account disabled and access reviewed |
| Excessive group membership | Unapproved membership present | Unapproved membership removed |
| Unauthorized privileged access | Unapproved elevated permissions | Privileged access revoked |
| Retained departmental access | Previous role permissions present | Previous role permissions removed |
| Excessive NTFS permissions | Unapproved permission assignment | Approved permissions configured |
| Separation of duties conflict | Conflicting role assignments | Approved role assignments |
| Expired temporary access | Access remains after expiration | Expired access revoked |
| Missing service account ownership | No documented owner | Approved owner documented |

All remediation activities require verified findings, simulated approval, configuration documentation, rollback planning, and post-remediation validation.

Account deletion requires separate approval and consideration of retention requirements.

## Evidence Integrity and Protection

Evidence collection will follow these principles:

- Collect evidence only from authorized lab systems.
- Record collection dates and times.
- Identify the source system.
- Identify the associated validation test.
- Preserve original assessment records.
- Document collection commands and procedures.
- Record assessment errors and limitations.
- Distinguish expected results from actual results.
- Maintain consistent evidence filenames.
- Record evidence modifications.
- Calculate SHA-256 hashes where appropriate.
- Protect original evidence from unauthorized changes.
- Sanitize copies before public publication.
- Verify evidence accuracy before final reporting.

## PowerShell Evidence Integrity Example

```powershell
Get-FileHash `
    -Path ".\ADUserInventory.csv" `
    -Algorithm SHA256
```

File hashes may be used to verify whether collected evidence has changed.

Original and sanitized copies will have separate hashes when their contents differ.

## Evidence Collection Workflow

```mermaid
flowchart TD
    A[Identify Evidence Requirement]
    A --> B[Collect Authorized Lab Evidence]
    B --> C[Record Source and Collection Date]
    C --> D[Verify Evidence Accuracy]
    D --> E[Preserve Original Evidence]
    E --> F[Associate Evidence with Finding]
    F --> G[Assess Security Risk]
    G --> H[Document Approved Remediation]
    H --> I[Collect Post-Remediation Evidence]
    I --> J[Create Sanitized Public Copy]
    J --> K[Review Evidence Quality]
    K --> L[Publish Approved Evidence]
```

## Evidence Record Template

Each evidence record will include:

- Evidence ID
- Evidence filename
- Collection date
- Collection time and time zone
- Source system
- Collection method
- Associated assessment scenario
- Associated validation test
- Associated security finding
- Expected result
- Actual result
- Verification status
- SHA-256 hash, where applicable
- Sanitization status
- Reviewer
- Additional notes

## Security Audit Metrics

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

## Evidence Quality Checklist

- [ ] Evidence collected from authorized lab systems.
- [ ] Collection date and source documented.
- [ ] Relevant assessment scenario identified.
- [ ] Associated validation test documented.
- [ ] Actual assessment results recorded.
- [ ] Security findings verified.
- [ ] Risk ratings supported by evidence.
- [ ] Access certification decisions documented.
- [ ] Remediation approvals recorded.
- [ ] Before-and-after configurations documented.
- [ ] Post-remediation validation completed.
- [ ] Original evidence securely retained.
- [ ] Public evidence sanitized.
- [ ] Sensitive information removed.
- [ ] Final evidence reviewed for accuracy.
- [ ] Final audit report completed.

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
- Security evidence collection
- Identity inventory assessment
- Access certification
- Privileged access assessment
- Security group auditing
- Resource permission assessment
- Least privilege assessment
- Separation of duties
- PowerShell automation
- Windows security event analysis
- Security risk assessment
- Security finding documentation
- Security remediation
- Evidence integrity verification
- Security control validation
- Executive security reporting

## Security and Privacy

All security evidence will be collected within an authorized and isolated virtual lab environment.

All employee identities, organizational resources, business records, and security scenarios are fictional.

The following information will not be published:

- Passwords
- Authentication credentials
- Authentication tokens
- Private cryptographic keys
- Product activation keys
- Real employee information
- Sensitive personal information
- Confidential organizational records
- Unsanitized security event exports

Original evidence will be retained securely outside the public repository.

Only reviewed and sanitized evidence will be published.

## Evidence Collection Progress

| Category | Planned | Completed |
|---|---|---|
| Identity and account inventories | 4 | 0 |
| Privileged access and security group assessments | 3 | 0 |
| Service account and password policy assessments | 2 | 0 |
| Resource permissions and separation of duties | 3 | 0 |
| Security events and access certification | 2 | 0 |
| Security findings, risk, remediation, and reporting | 4 | 0 |
| Total | 18 | 0 |

## References

- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Active Directory PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-30 Risk Assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - Security evidence collection requirements have been established.

Individual evidence files, verified security findings, access certification results, remediation records, and final security audit reports will be generated during hands-on implementation.

## Navigation

- [Return to Project 4](../README.md)
- [IAM Security Audit Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Implementation Screenshots](../screenshots/README.md)
- [PowerShell Automation Scripts](../scripts/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Collect the evidence. Verify the findings. Demonstrate accountability.**
