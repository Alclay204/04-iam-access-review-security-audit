# Project 04 - IAM Access Review and Security Audit

![Project Status](https://img.shields.io/badge/Status-Planned-lightgrey)
![Active Directory](https://img.shields.io/badge/Active%20Directory-IAM-blue)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-blue)
![Security](https://img.shields.io/badge/Security-Access%20Governance-darkgreen)
![GRC](https://img.shields.io/badge/GRC-Security%20Auditing-orange)

## Project Overview

This project demonstrates Identity and Access Management (IAM) and Identity Governance and Administration (IGA) through a simulated enterprise access review and security audit.

The project focuses on reviewing employee identities, identifying excessive permissions, detecting inactive and orphaned accounts, evaluating privileged access, conducting access certification, and documenting security remediation.

PowerShell automation will support identity inventories, security group auditing, permission assessments, security event analysis, and audit reporting.

## Project Objectives

- Conduct an enterprise identity and access review.
- Perform periodic access certification.
- Identify inactive and orphaned accounts.
- Identify excessive access permissions.
- Review privileged account memberships.
- Identify unauthorized security group assignments.
- Evaluate Role-Based Access Control effectiveness.
- Validate the principle of least privilege.
- Assess separation of duties conflicts.
- Review Windows security event logs.
- Automate identity security assessments using PowerShell.
- Document security findings and remediation.
- Produce professional security audit reports.
- Demonstrate Governance, Risk, and Compliance skills.

## Project Status

Planned - Repository setup is in progress.

Hands-on implementation, security testing, evidence collection, and final reporting remain pending.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Network | 192.168.75.0/24 |
| Server IP Address | 192.168.75.10 |
| Client IP Address | 192.168.75.20 |
| DNS Server | 192.168.75.10 |
| Automation | Windows PowerShell 5.1 |
| Directory Services | Active Directory Domain Services |
| File System | NTFS |
| File Sharing | SMB |
| Security Monitoring | Windows Event Viewer |

## IAM Security Audit Architecture

```mermaid
flowchart TD
    A[Active Directory Environment]
    A --> B[Employee Identity Inventory]
    A --> C[Security Group Inventory]
    A --> D[Privileged Account Inventory]
    A --> E[Resource Permission Inventory]
    B --> F[IAM Access Review]
    C --> F
    D --> F
    E --> F
    F --> G[Access Certification]
    G --> H[Security Risk Assessment]
    H --> I[Security Findings]
    I --> J[Approved Remediation]
    J --> K[Post-Remediation Validation]
    K --> L[Final Security Audit Report]
```

## Enterprise Departments

| Department | Security Group |
|---|---|
| Information Technology | SG-IT |
| Human Resources | SG-HR |
| Finance | SG-Finance |
| Operations | SG-Operations |
| Sales | SG-Sales |
| Management | SG-Management |
| Help Desk | SG-HelpDesk |

## Fictional Employee Identities

| Employee ID | Employee Name | Username | Department | Job Role |
|---|---|---|---|---|
| EMP001 | James Carter | jcarter | IT | Systems Administrator |
| EMP002 | Sarah Mitchell | smitchell | HR | HR Specialist |
| EMP003 | Michael Brooks | mbrooks | Finance | Financial Analyst |
| EMP004 | Jessica Morgan | jmorgan | Operations | Operations Specialist |
| EMP005 | David Wilson | dwilson | Sales | Sales Representative |
| EMP006 | Ashley Parker | aparker | Management | Department Manager |
| EMP007 | Robert Davis | rdavis | Help Desk | IT Support Specialist |

Additional fictional accounts will be created to simulate security findings and access governance scenarios.

All employee identities and organizational records are fictional.

## Access Review Scope

| Review Area | Assessment Objective |
|---|---|
| Active Directory Users | Verify account status and ownership |
| Inactive Accounts | Identify accounts requiring inactivity review |
| Orphaned Accounts | Identify accounts without valid business ownership |
| Disabled Accounts | Verify access removal and retention requirements |
| Security Groups | Validate approved group memberships |
| Privileged Accounts | Review administrative access assignments |
| Service Accounts | Verify ownership and business justification |
| Password Policies | Review applicable password policy configurations |
| NTFS Permissions | Identify excessive resource permissions |
| SMB Permissions | Review shared resource access |
| Separation of Duties | Identify conflicting access responsibilities |
| Security Event Logs | Review account and permission changes |
| Access Certification | Confirm continued business access requirements |
| Remediation | Correct and validate identified security weaknesses |

## Planned Security Assessment Scenarios

| Scenario ID | Simulated Security Condition | Expected Review Action |
|---|---|---|
| AUD-001 | Inactive employee account | Review inactivity and business requirements |
| AUD-002 | Orphaned employee account | Verify ownership and initiate approved removal |
| AUD-003 | Former employee account remains enabled | Disable account after verification and approval |
| AUD-004 | Excessive security group membership | Remove unapproved membership |
| AUD-005 | Unauthorized privileged account | Review and revoke unapproved privileges |
| AUD-006 | Employee retains previous departmental access | Remove unnecessary permissions |
| AUD-007 | Unapproved direct NTFS permission | Review and correct permission assignment |
| AUD-008 | Excessive Full Control permission | Reduce access to approved requirements |
| AUD-009 | Separation of duties conflict | Review and resolve conflicting assignments |
| AUD-010 | Service account without documented owner | Establish ownership and review requirements |
| AUD-011 | Password never expires configuration | Review business justification and account type |
| AUD-012 | Expired temporary access | Revoke expired access |
| AUD-013 | Unapproved cross-department access | Remove unauthorized permissions |
| AUD-014 | Missing security auditing configuration | Configure appropriate auditing |
| AUD-015 | Access certification not completed | Obtain simulated resource owner review |

These scenarios represent planned lab conditions, not confirmed security findings.

## Access Certification Workflow

```mermaid
flowchart TD
    A[Initiate Access Review]
    A --> B[Collect Identity and Permission Inventory]
    B --> C[Identify Resource Owners]
    C --> D[Review Employee Access]
    D --> E{Access Still Required}
    E -->|Yes| F[Certify Access]
    E -->|No| G[Recommend Access Revocation]
    E -->|Uncertain| H[Request Additional Review]
    H --> D
    G --> I[Obtain Approval]
    I --> J[Implement Remediation]
    J --> K[Validate Corrective Action]
    F --> L[Document Certification Results]
    K --> L
    L --> M[Generate Final Access Review Report]
```

## Proposed Access Review Policy

| Control | Proposed Lab Requirement |
|---|---|
| Standard User Access Review | Quarterly |
| Privileged Account Review | Monthly |
| Service Account Review | Quarterly |
| Inactive Account Threshold | 90 days |
| Temporary Access | Documented expiration date |
| Employee Termination | Prompt access revocation upon verified termination |
| Employee Role Change | Review previous and new access requirements |
| Access Exceptions | Documented approval and expiration |
| Administrative Access | Restricted to approved privileged identities |
| Security Findings | Documented severity and remediation owner |

These frequencies and thresholds are proposed educational lab policies, not universal regulatory requirements.

Account inactivity will be evaluated using available logon attributes, account creation dates, business ownership, and other supporting information.

## Access Certification Decisions

| Decision | Description |
|---|---|
| Certify | Existing access remains appropriate |
| Revoke | Existing access is no longer required |
| Modify | Existing permissions require adjustment |
| Investigate | Additional information is required |
| Exception | Temporary approved access exception |
| Pending | Review has not been completed |

## Planned PowerShell Automation

| ID | Script Name | Purpose |
|---|---|---|
| 01 | 01-Get-ADUserInventory.ps1 | Export Active Directory user inventory |
| 02 | 02-Find-InactiveAccounts.ps1 | Identify potentially inactive accounts |
| 03 | 03-Find-OrphanedAccounts.ps1 | Identify accounts without approved ownership records |
| 04 | 04-Get-DisabledAccounts.ps1 | Review disabled employee accounts |
| 05 | 05-Get-PrivilegedAccounts.ps1 | Inventory privileged account memberships |
| 06 | 06-Get-SecurityGroupAudit.ps1 | Audit security group assignments |
| 07 | 07-Find-ExcessivePermissions.ps1 | Identify unapproved access assignments |
| 08 | 08-Get-ServiceAccountInventory.ps1 | Review service account configurations |
| 09 | 09-Get-PasswordPolicyAudit.ps1 | Review password policies and account settings |
| 10 | 10-Get-NTFSPermissionAudit.ps1 | Audit NTFS access permissions |
| 11 | 11-Get-SMBPermissionAudit.ps1 | Audit SMB share permissions |
| 12 | 12-Find-SeparationOfDutiesConflicts.ps1 | Identify conflicting role assignments |
| 13 | 13-Get-SecurityEventAudit.ps1 | Collect relevant Windows security events |
| 14 | 14-Export-AccessCertification.ps1 | Generate access certification records |
| 15 | 15-Invoke-AccessRemediation.ps1 | Perform approved access remediation |
| 16 | 16-Generate-IAMAuditReport.ps1 | Generate final IAM security audit report |

All scripts are planned and will be developed and tested during implementation.

## Planned PowerShell Command Examples

### Review Active Directory Users

```powershell
Get-ADUser -Filter * -Properties Enabled,
    LastLogonDate, PasswordLastSet |
    Select-Object Name, SamAccountName, Enabled,
        LastLogonDate, PasswordLastSet
```

### Identify Potentially Inactive Accounts

```powershell
Search-ADAccount -AccountInactive `
    -UsersOnly `
    -TimeSpan (New-TimeSpan -Days 90)
```

### Review Disabled Accounts

```powershell
Search-ADAccount -AccountDisabled -UsersOnly
```

### Review Domain Administrators

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive
```

### Review Domain Password Policy

```powershell
Get-ADDefaultDomainPasswordPolicy
```

### Review Account Management Security Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4720,4722,4725,4726,4728,4729
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 100
```

These commands are illustrative examples and require the appropriate modules, permissions, and lab configuration.

Inactivity results require manual verification. Replicated logon attributes may not reflect the most recent authentication activity.

No account will be disabled or deleted solely because an automated script identifies it as inactive.

## Security Risk Assessment

Security findings will be evaluated using likelihood and impact.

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

Risk Score = Likelihood x Impact

### Proposed Risk Classification

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

This scoring model is a simplified educational risk assessment method.

## Planned Security Finding Categories

- Inactive employee accounts
- Orphaned employee accounts
- Excessive security group membership
- Unauthorized administrative privileges
- Unapproved direct resource permissions
- Inappropriate service account configurations
- Separation of duties conflicts
- Expired temporary access
- Incomplete employee offboarding
- Unauthorized cross-department access
- Missing access certification
- Insufficient security auditing

## Security Remediation Workflow

```mermaid
flowchart TD
    A[Identify Security Finding]
    A --> B[Verify Supporting Evidence]
    B --> C[Assess Likelihood and Impact]
    C --> D[Assign Risk Severity]
    D --> E[Develop Remediation Plan]
    E --> F[Obtain Simulated Approval]
    F --> G[Back Up Existing Configuration]
    G --> H[Implement Corrective Action]
    H --> I[Perform Security Retesting]
    I --> J{Finding Resolved}
    J -->|No| E
    J -->|Yes| K[Document Closure]
    K --> L[Update Final Audit Report]
```

## Windows Security Event Monitoring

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

Event availability depends on the applicable Windows audit policies and system configurations.

## Repository Structure

```text
04-iam-access-review-security-audit/
|
|-- architecture/
|   |-- README.md
|
|-- documentation/
|   |-- README.md
|
|-- evidence/
|   |-- README.md
|
|-- screenshots/
|   |-- README.md
|
|-- scripts/
|   |-- README.md
|
|-- templates/
|   |-- README.md
|
|-- README.md
```

## Planned Deliverables

| Deliverable | Planned Quantity | Status |
|---|---|---|
| Architecture diagrams | 5 | Pending |
| Technical documentation | 20 | Pending |
| Implementation screenshots | 30 | Pending |
| PowerShell automation scripts | 16 | Pending |
| Security evidence files | 18 | Pending |
| Reusable governance templates | 20 | Pending |
| Security validation tests | 30 | Pending |
| Simulated security scenarios | 15 | Pending |

## Project Implementation Roadmap

- [ ] Complete repository setup.
- [ ] Complete required previous IAM lab projects.
- [ ] Verify Active Directory lab functionality.
- [ ] Establish access review policies.
- [ ] Create simulated security assessment scenarios.
- [ ] Collect employee identity inventory.
- [ ] Review inactive employee accounts.
- [ ] Review orphaned employee accounts.
- [ ] Review disabled accounts.
- [ ] Review privileged accounts.
- [ ] Review service accounts.
- [ ] Audit security group memberships.
- [ ] Audit NTFS permissions.
- [ ] Audit SMB share permissions.
- [ ] Assess separation of duties.
- [ ] Conduct access certification.
- [ ] Analyze Windows security events.
- [ ] Document security findings.
- [ ] Assign risk severity ratings.
- [ ] Obtain simulated remediation approval.
- [ ] Implement corrective actions.
- [ ] Perform post-remediation validation.
- [ ] Collect and sanitize security evidence.
- [ ] Generate final security audit report.
- [ ] Document lessons learned.
- [ ] Update project completion status.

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

- Identity and Access Management (IAM)
- Identity Governance and Administration (IGA)
- Governance, Risk, and Compliance (GRC)
- Active Directory administration
- Access certification
- User access reviews
- Privileged account auditing
- Role-Based Access Control
- Least privilege assessment
- Separation of duties
- PowerShell automation
- Security event analysis
- Security control assessment
- Risk assessment
- Security remediation
- Change management
- Security evidence collection
- Technical documentation
- Compliance reporting

## Technologies and Tools

- VMware Workstation Pro
- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services
- Active Directory Users and Computers
- Group Policy Management
- Windows PowerShell
- Windows Event Viewer
- NTFS Access Control Lists
- SMB File Sharing
- Microsoft Excel
- Markdown
- Mermaid
- GitHub

## Security and Privacy

All activities will be performed within an authorized and isolated virtual lab environment.

All employee identities, organizational resources, business records, and security scenarios are fictional.

Passwords, authentication credentials, private cryptographic keys, authentication tokens, product activation keys, and sensitive personal information will not be published.

All public security evidence will be reviewed and sanitized before publication.

## Related IAM Projects

| Project | Description |
|---|---|
| Project 01 | [Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab) |
| Project 02 | [User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding) |
| Project 03 | [Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control) |
| Project 04 | IAM Access Review and Security Audit |
| Project 05 | Privileged Access Management - Planned |

## References

- [Microsoft Active Directory PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)

## About the Author

**Almetric Clay**

- Retired U.S. Army Sergeant First Class (SFC)
- Bachelor of Science in Information and Cybersecurity Operations Student
- ECPI University
- GPA: 4.00
- Expected Graduation: August 2027
- Aspiring IAM and Cybersecurity Professional

This project is part of my professional cybersecurity portfolio, demonstrating practical identity security, technical administration, governance, risk assessment, and security auditing skills.

## Main Portfolio

[Return to IAM Cybersecurity Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Review the identities. Assess the risk. Remediate the access. Validate the security.**
