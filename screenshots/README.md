# IAM Access Review and Security Audit Screenshots

## Overview

This folder contains the planned visual implementation evidence for my IAM Access Review and Security Audit project.

Screenshots will demonstrate identity governance, Active Directory security auditing, access certification, privileged account assessment, excessive permission detection, PowerShell automation, risk assessment, and security remediation.

Each screenshot will document an actual configuration, assessment activity, security finding, or validation result within an authorized virtual lab environment.

## Screenshot Objectives

- Demonstrate Active Directory security auditing.
- Document employee identity inventories.
- Identify inactive employee accounts.
- Identify orphaned employee accounts.
- Review disabled and former employee accounts.
- Review privileged account memberships.
- Assess service account configurations.
- Identify excessive security group memberships.
- Review NTFS and SMB permissions.
- Validate Role-Based Access Control.
- Document access certification decisions.
- Demonstrate PowerShell automation.
- Analyze Windows security events.
- Document security risks.
- Demonstrate approved security remediation.
- Validate corrective actions.
- Provide professional cybersecurity portfolio evidence.

## Planned Screenshot Inventory

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-VMware-Lab-Environment.png | VMware virtual lab environment | Pending |
| 02 | 02-Active-Directory-OU-Structure.png | Active Directory organizational units | Pending |
| 03 | 03-Employee-Identity-Inventory.png | Fictional employee account inventory | Pending |
| 04 | 04-Security-Assessment-Accounts.png | Simulated security assessment accounts | Pending |
| 05 | 05-PowerShell-User-Inventory.png | PowerShell user inventory results | Pending |
| 06 | 06-Inactive-Account-Detection.png | Potentially inactive account detection | Pending |
| 07 | 07-Orphaned-Account-Detection.png | Missing account ownership assessment | Pending |
| 08 | 08-Disabled-Account-Review.png | Disabled employee account inventory | Pending |
| 09 | 09-Former-Employee-Account.png | Enabled former employee account finding | Pending |
| 10 | 10-Privileged-Account-Inventory.png | Administrative account inventory | Pending |
| 11 | 11-Domain-Admins-Membership.png | Domain Admins membership review | Pending |
| 12 | 12-Nested-Privileged-Membership.png | Indirect privileged group membership | Pending |
| 13 | 13-Service-Account-Inventory.png | Service account inventory and ownership | Pending |
| 14 | 14-Password-Policy-Assessment.png | Domain password policy review | Pending |
| 15 | 15-Security-Group-Audit.png | Security group membership assessment | Pending |
| 16 | 16-Excessive-Group-Membership.png | Unapproved security group membership | Pending |
| 17 | 17-AGDLP-Group-Nesting-Review.png | AGDLP security group validation | Pending |
| 18 | 18-NTFS-Permission-Audit.png | NTFS permission assessment | Pending |
| 19 | 19-SMB-Permission-Audit.png | SMB share permission assessment | Pending |
| 20 | 20-Unauthorized-Resource-Access.png | Simulated unauthorized resource access | Pending |
| 21 | 21-Separation-of-Duties-Review.png | Conflicting role assignment assessment | Pending |
| 22 | 22-Expired-Temporary-Access.png | Expired temporary access assessment | Pending |
| 23 | 23-Access-Certification-Results.png | Simulated access certification decisions | Pending |
| 24 | 24-Windows-Security-Event-Logs.png | Windows account management security events | Pending |
| 25 | 25-Security-Risk-Assessment.png | Security finding risk classification | Pending |
| 26 | 26-Before-Remediation.png | Verified security weakness before correction | Pending |
| 27 | 27-PowerShell-Remediation.png | Approved corrective action execution | Pending |
| 28 | 28-After-Remediation.png | Corrected security configuration | Pending |
| 29 | 29-Post-Remediation-Validation.png | Authorized and unauthorized access retesting | Pending |
| 30 | 30-Final-IAM-Security-Audit-Report.png | Final security audit report summary | Pending |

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
| Automation | Windows PowerShell 5.1 |
| Directory Services | Active Directory Domain Services |
| File System | NTFS |
| File Sharing | SMB |
| Security Monitoring | Windows Event Viewer |

## Fictional Employee Identities

| Employee ID | Employee Name | Username | Department |
|---|---|---|---|
| EMP001 | James Carter | jcarter | IT |
| EMP002 | Sarah Mitchell | smitchell | HR |
| EMP003 | Michael Brooks | mbrooks | Finance |
| EMP004 | Jessica Morgan | jmorgan | Operations |
| EMP005 | David Wilson | dwilson | Sales |
| EMP006 | Ashley Parker | aparker | Management |
| EMP007 | Robert Davis | rdavis | Help Desk |

All employee identities are fictional.

## Proposed Security Assessment Accounts

| Account | Simulated Security Condition | Expected Evidence |
|---|---|---|
| lab.inactive01 | Potentially inactive account | Logon attributes and ownership review |
| lab.orphan01 | Missing ownership record | Identity inventory comparison |
| lab.former01 | Former employee account remains enabled | Account status and employment record |
| lab.excess01 | Excessive group membership | Before-and-after group membership |
| lab.privileged01 | Unapproved privileged access | Privileged membership assessment |
| lab.transfer01 | Retained previous departmental access | Previous and current role comparison |
| lab.temporary01 | Expired temporary access | Access expiration and removal evidence |
| svc.lab01 | Missing service account ownership | Service account ownership assessment |

These accounts are planned test identities and have not yet been created.

## Screenshot Collection Workflow

```mermaid
flowchart TD
    A[Verify Lab Environment]
    A --> B[Capture Identity Inventory]
    B --> C[Capture Account Assessment]
    C --> D[Capture Privileged Access Review]
    D --> E[Capture Permission Assessment]
    E --> F[Capture Access Certification]
    F --> G[Capture Security Event Evidence]
    G --> H[Capture Risk Assessment]
    H --> I[Capture Before Remediation]
    I --> J[Capture Approved Corrective Action]
    J --> K[Capture After Remediation]
    K --> L[Capture Security Validation]
    L --> M[Review and Sanitize Evidence]
    M --> N[Upload Approved Screenshots]
```

## Planned Security Assessment Evidence

| Scenario ID | Simulated Security Condition | Required Evidence |
|---|---|---|
| AUD-001 | Inactive employee account | Account creation, logon attributes, and review results |
| AUD-002 | Orphaned employee account | Account inventory and ownership comparison |
| AUD-003 | Former employee account remains enabled | Employment status and account status |
| AUD-004 | Excessive security group membership | Approved and observed group memberships |
| AUD-005 | Unauthorized privileged account | Privileged group membership and approval records |
| AUD-006 | Retained previous departmental access | Previous and current role assignments |
| AUD-007 | Unapproved direct NTFS permission | Access control entry and approved baseline |
| AUD-008 | Excessive Full Control permission | Permission configuration and business requirements |
| AUD-009 | Separation of duties conflict | Conflicting role assignments |
| AUD-010 | Service account without documented owner | Service account inventory and ownership records |
| AUD-011 | Password never expires configuration | Account configuration and exception review |
| AUD-012 | Expired temporary access | Expiration record and observed permissions |
| AUD-013 | Unapproved cross-department access | Effective access test and approved RBAC matrix |
| AUD-014 | Missing security auditing configuration | Audit policy assessment |
| AUD-015 | Access certification not completed | Pending certification and review records |

These scenarios represent planned lab conditions rather than confirmed vulnerabilities.

## Planned PowerShell Screenshot Evidence

### Active Directory User Inventory

```powershell
Get-ADUser -Filter * -Properties Enabled,
    LastLogonDate, PasswordLastSet |
    Select-Object Name, SamAccountName, Enabled,
        LastLogonDate, PasswordLastSet
```

### Potentially Inactive Accounts

```powershell
Search-ADAccount -AccountInactive `
    -UsersOnly `
    -TimeSpan (New-TimeSpan -Days 90)
```

### Disabled Employee Accounts

```powershell
Search-ADAccount -AccountDisabled -UsersOnly
```

### Domain Admins Membership

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive
```

### Employee Security Group Membership

```powershell
Get-ADPrincipalGroupMembership -Identity "jcarter" |
    Select-Object Name, GroupScope, GroupCategory
```

### Domain Password Policy

```powershell
Get-ADDefaultDomainPasswordPolicy
```

### NTFS Permission Assessment

```powershell
(Get-Acl -Path "C:\CorporateShares\HR").Access |
    Select-Object IdentityReference,
        FileSystemRights,
        AccessControlType,
        IsInherited
```

### SMB Share Permission Assessment

```powershell
Get-SmbShareAccess -Name "HR"
```

### Security Event Review

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4720,4722,4725,4726,4728,4729,4738
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 100
```

These commands are illustrative examples and will be executed during authorized hands-on implementation.

Appropriate PowerShell modules, permissions, and security audit configurations are required.

Automated inactivity detection requires manual verification.

## Windows Security Event Screenshot Evidence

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

Event 1102 will be reviewed if available. Security logs will not be cleared solely to generate portfolio evidence.

An individual security event does not automatically establish malicious activity.

## Before-and-After Remediation Evidence

| Security Condition | Before Remediation | After Remediation |
|---|---|---|
| Inactive account | Verified inactivity and business review | Approved account status |
| Orphaned account | Missing ownership documentation | Assigned owner or approved access removal |
| Former employee account | Account remains enabled | Account disabled and access reviewed |
| Excessive group membership | Unapproved membership present | Unapproved membership removed |
| Unauthorized privileged access | Unapproved elevated permissions | Privileged access revoked |
| Retained departmental access | Previous department permissions present | Previous access removed |
| Excessive NTFS permissions | Unapproved permission assignment | Approved permission configuration |
| Separation of duties conflict | Conflicting role assignments | Approved role assignments |
| Expired temporary access | Access remains after expiration | Expired access revoked |
| Missing service account ownership | No documented owner | Approved owner documented |

These are expected remediation outcomes, not completed security changes.

All corrective actions require simulated approval, configuration documentation, rollback planning, and post-remediation validation.

## Post-Remediation Access Validation

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| VAL-001 | Authorized employee authentication | Successful |
| VAL-002 | Disabled former employee authentication | Denied |
| VAL-003 | Approved departmental resource access | Allowed |
| VAL-004 | Unauthorized cross-department access | Denied |
| VAL-005 | Read-only employee modification attempt | Denied |
| VAL-006 | Approved employee modification attempt | Allowed |
| VAL-007 | Revoked privileged group membership | No longer assigned |
| VAL-008 | Expired temporary access | No longer available |
| VAL-009 | Required service account functionality | Operational |
| VAL-010 | Required administrative access | Preserved |

Access testing will use the appropriate fictional employee identities rather than administrative accounts.

New authentication sessions will be established where necessary to ensure updated security group memberships are reflected in access tokens.

Actual results will be recorded during implementation.

## Screenshot Documentation Standards

Each screenshot will include, where applicable:

- Screenshot identification number.
- Associated security validation test.
- Associated security finding.
- Date and time of collection.
- System or resource being assessed.
- Relevant fictional account.
- Command or configuration being reviewed.
- Expected result.
- Actual result.
- Pass or fail status.
- Supporting security event.
- Remediation status.
- Post-remediation validation result.

## Screenshot Naming Convention

All screenshot filenames will use the following format:

```text
XX-Descriptive-Screenshot-Name.png
```

Examples:

```text
06-Inactive-Account-Detection.png
11-Domain-Admins-Membership.png
16-Excessive-Group-Membership.png
26-Before-Remediation.png
28-After-Remediation.png
29-Post-Remediation-Validation.png
```

Additional screenshots may use descriptive suffixes when multiple images are required.

## Screenshot Caption Template

```text
Screenshot ID:
Screenshot Title:
Collection Date:
System:
Test Account:
Associated Validation Test:
Associated Security Finding:
Assessment Objective:
Expected Result:
Actual Result:
Validation Status:
Security Control:
Additional Notes:
```

## Screenshot Quality Checklist

- [ ] Screenshot clearly displays the relevant configuration.
- [ ] Commands and results are readable.
- [ ] Relevant fictional account information is visible.
- [ ] Assessment results are clearly identified.
- [ ] Screenshot filename follows the naming convention.
- [ ] Screenshot is associated with a validation test.
- [ ] Before-and-after evidence is clearly distinguished.
- [ ] Actual results are accurately documented.
- [ ] Passwords and credentials are excluded.
- [ ] Sensitive personal information is excluded.
- [ ] Unrelated desktop information is excluded.
- [ ] Screenshot has been reviewed before publication.

## Security Framework Alignment

This educational project explores security practices associated with:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-3: Access Enforcement
- NIST SP 800-53 AC-5: Separation of Duties
- NIST SP 800-53 AC-6: Least Privilege
- NIST SP 800-53 IA-4: Identifier Management
- NIST SP 800-53 IA-5: Authenticator Management
- NIST SP 800-53 AU-2: Event Logging
- NIST SP 800-53 AU-6: Audit Record Review, Analysis, and Reporting
- NIST SP 800-53 AU-9: Protection of Audit Information
- NIST SP 800-53 CA-2: Control Assessments
- NIST SP 800-53 CA-5: Plan of Action and Milestones
- NIST SP 800-53 CA-7: Continuous Monitoring
- NIST SP 800-53 RA-3: Risk Assessment
- NIST SP 800-53 CM-3: Configuration Change Control
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- CIS Control 8: Audit Log Management
- Zero Trust security principles

This project does not represent formal compliance certification.

## Skills Being Demonstrated

- Identity and Access Management
- Identity Governance and Administration
- Governance, Risk, and Compliance
- Active Directory administration
- Active Directory security auditing
- Account lifecycle assessment
- Inactive account detection
- Orphaned account detection
- Privileged access auditing
- Service account governance
- Security group assessment
- NTFS permission auditing
- SMB permission auditing
- PowerShell automation
- Access certification
- Security event analysis
- Security risk assessment
- Security remediation
- Security control validation
- Technical evidence collection

## Security and Privacy

All screenshots will be collected within an authorized and isolated virtual lab environment.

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
- Unrelated personal desktop information

Original evidence will be retained securely.

All public screenshots will be reviewed and sanitized before publication.

## Screenshot Collection Progress

| Category | Planned | Completed |
|---|---|---|
| Lab environment and identity inventory | 5 | 0 |
| Account and privileged access assessment | 9 | 0 |
| Security group and resource permission assessment | 8 | 0 |
| Access certification and security analysis | 3 | 0 |
| Remediation and final validation | 5 | 0 |
| Total | 30 | 0 |

## Project Status

Planned - Screenshot collection requirements have been established.

Actual screenshots will be captured, reviewed, sanitized, and uploaded during hands-on implementation.

## Navigation

- [Return to Project 4](../README.md)
- [IAM Security Audit Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Capture the evidence. Demonstrate the controls. Verify the results.**
