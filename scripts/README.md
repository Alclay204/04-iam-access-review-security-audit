# IAM Access Review and Security Audit PowerShell Scripts

## Overview

This folder contains the planned PowerShell automation scripts for my IAM Access Review and Security Audit project.

These scripts will automate identity inventories, Active Directory security assessments, inactive account detection, orphaned account detection, privileged access auditing, resource permission assessments, access certification, security remediation, and final audit reporting.

All scripts will be developed and tested within an authorized and isolated virtual lab environment.

## Automation Objectives

- Automate Active Directory user inventories.
- Identify potentially inactive accounts.
- Identify accounts without documented ownership.
- Review disabled employee accounts.
- Audit privileged account memberships.
- Identify excessive security group memberships.
- Review service account configurations.
- Assess password policy configurations.
- Audit NTFS access permissions.
- Audit SMB share permissions.
- Identify separation of duties conflicts.
- Collect Windows security events.
- Generate access certification records.
- Perform approved security remediation.
- Generate professional IAM security audit reports.
- Reduce repetitive administrative tasks.
- Improve security assessment consistency.
- Maintain administrative accountability.

## Planned PowerShell Scripts

| ID | Script Name | Description | Status |
|---|---|---|---|
| 01 | 01-Get-ADUserInventory.ps1 | Export Active Directory user inventory | Pending |
| 02 | 02-Find-InactiveAccounts.ps1 | Identify potentially inactive accounts | Pending |
| 03 | 03-Find-OrphanedAccounts.ps1 | Identify accounts without approved ownership records | Pending |
| 04 | 04-Get-DisabledAccounts.ps1 | Review disabled employee accounts | Pending |
| 05 | 05-Get-PrivilegedAccounts.ps1 | Inventory privileged account memberships | Pending |
| 06 | 06-Get-SecurityGroupAudit.ps1 | Audit security group assignments | Pending |
| 07 | 07-Find-ExcessivePermissions.ps1 | Identify unapproved access assignments | Pending |
| 08 | 08-Get-ServiceAccountInventory.ps1 | Review service account configurations | Pending |
| 09 | 09-Get-PasswordPolicyAudit.ps1 | Review password policies and account settings | Pending |
| 10 | 10-Get-NTFSPermissionAudit.ps1 | Audit NTFS access permissions | Pending |
| 11 | 11-Get-SMBPermissionAudit.ps1 | Audit SMB share permissions | Pending |
| 12 | 12-Find-SeparationOfDutiesConflicts.ps1 | Identify conflicting role assignments | Pending |
| 13 | 13-Get-SecurityEventAudit.ps1 | Collect relevant Windows security events | Pending |
| 14 | 14-Export-AccessCertification.ps1 | Generate access certification records | Pending |
| 15 | 15-Invoke-AccessRemediation.ps1 | Perform approved access remediation | Pending |
| 16 | 16-Generate-IAMAuditReport.ps1 | Generate final IAM security audit report | Pending |

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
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

## Required PowerShell Modules

| Module | Purpose |
|---|---|
| ActiveDirectory | Active Directory user and group management |
| SmbShare | SMB share permission auditing |
| Microsoft.PowerShell.Security | Security configuration and access control |
| Microsoft.PowerShell.Management | File system and system administration |
| Microsoft.PowerShell.Utility | Data processing and report generation |
| Microsoft.PowerShell.Diagnostics | Windows security event collection |
| GroupPolicy | Group Policy configuration assessment |
| Microsoft.PowerShell.LocalAccounts | Local account and group assessment |

Module availability depends on the operating system, installed administrative tools, and PowerShell architecture.

The LocalAccounts module will be used on the Windows 11 client where applicable.

## PowerShell Automation Architecture

```mermaid
flowchart TD
    A[Active Directory Environment]
    A --> B[Identity Inventory Scripts]
    A --> C[Privileged Access Audit Scripts]
    A --> D[Security Group Audit Scripts]
    E[NTFS and SMB Resources] --> F[Permission Audit Scripts]
    G[Windows Security Logs] --> H[Security Event Audit Scripts]
    B --> I[Access Assessment]
    C --> I
    D --> I
    F --> I
    H --> I
    J[Approved Access Baseline] --> I
    I --> K[Security Findings]
    K --> L[Access Certification]
    L --> M[Risk Assessment]
    M --> N[Approved Remediation]
    N --> O[Security Validation]
    O --> P[Final IAM Audit Report]
```

## Automation Categories

### Identity Inventory and Account Assessment

- 01-Get-ADUserInventory.ps1
- 02-Find-InactiveAccounts.ps1
- 03-Find-OrphanedAccounts.ps1
- 04-Get-DisabledAccounts.ps1

### Privileged Access and Security Group Auditing

- 05-Get-PrivilegedAccounts.ps1
- 06-Get-SecurityGroupAudit.ps1
- 07-Find-ExcessivePermissions.ps1

### Service Account and Password Policy Assessment

- 08-Get-ServiceAccountInventory.ps1
- 09-Get-PasswordPolicyAudit.ps1

### Resource Permissions and Separation of Duties

- 10-Get-NTFSPermissionAudit.ps1
- 11-Get-SMBPermissionAudit.ps1
- 12-Find-SeparationOfDutiesConflicts.ps1

### Security Monitoring and Access Certification

- 13-Get-SecurityEventAudit.ps1
- 14-Export-AccessCertification.ps1

### Security Remediation and Reporting

- 15-Invoke-AccessRemediation.ps1
- 16-Generate-IAMAuditReport.ps1

## Planned PowerShell Command Examples

The following commands illustrate the techniques that will be incorporated into the planned automation scripts.

### 01 - Active Directory User Inventory

```powershell
Import-Module ActiveDirectory

Get-ADUser -Filter * -Properties `
    Enabled, Department, Title, LastLogonDate, `
    PasswordLastSet, whenCreated |
    Select-Object Name, SamAccountName, Enabled,
        Department, Title, LastLogonDate,
        PasswordLastSet, whenCreated
```

### 02 - Potentially Inactive Account Detection

```powershell
Search-ADAccount -AccountInactive `
    -UsersOnly `
    -TimeSpan (New-TimeSpan -Days 90) |
    Select-Object Name, SamAccountName,
        Enabled, LastLogonDate
```

The proposed inactivity threshold is 90 days.

Results require manual verification using account creation dates, available authentication records, account ownership, and business requirements.

### 03 - Orphaned Account Detection

```powershell
$ApprovedUsers = Import-Csv `
    -Path ".\EmployeeIdentityInventory.csv"

$ADUsers = Get-ADUser `
    -Filter * `
    -SearchBase "OU=Users,OU=Corporate,DC=corp,DC=example,DC=test"

$ADUsers | Where-Object {
    $_.SamAccountName -notin $ApprovedUsers.SamAccountName
} | Select-Object Name, SamAccountName, Enabled
```

The approved identity inventory must exist before this command is executed.

Unmatched accounts are candidates for investigation, not automatically confirmed orphaned accounts.

Service accounts and approved exceptions require separate review.

### 04 - Disabled Account Inventory

```powershell
Search-ADAccount -AccountDisabled -UsersOnly |
    Select-Object Name, SamAccountName, Enabled
```

### 05 - Privileged Account Inventory

```powershell
$PrivilegedGroups = @(
    "Domain Admins",
    "Enterprise Admins",
    "Schema Admins",
    "Administrators",
    "Account Operators",
    "Server Operators",
    "Backup Operators",
    "Group Policy Creator Owners",
    "DNSAdmins"
)

foreach ($Group in $PrivilegedGroups) {
    try {
        Get-ADGroupMember `
            -Identity $Group `
            -Recursive `
            -ErrorAction Stop |
            Select-Object `
                @{Name="PrivilegedGroup";Expression={$Group}},
                Name, SamAccountName, ObjectClass
    }
    catch {
        Write-Warning "Unable to review group: $Group"
    }
}
```

The completed script will distinguish direct and indirect memberships and report unavailable groups separately.

Delegated administrative permissions and local administrator memberships will also require assessment.

### 06 - Security Group Membership Audit

```powershell
Get-ADGroup -Filter * -Properties Members |
    Select-Object Name, GroupScope, GroupCategory,
        @{Name="DirectMemberCount";Expression={
            $_.Members.Count
        }}
```

### 07 - Excessive Permission Detection

```powershell
$ApprovedGroups = @(
    "SG-IT",
    "Domain Users"
)

Get-ADPrincipalGroupMembership -Identity "jcarter" |
    Where-Object {
        $_.Name -notin $ApprovedGroups
    } |
    Select-Object Name, GroupScope, GroupCategory
```

This example uses a simplified approved group baseline.

The completed script will evaluate approved exceptions, nested memberships, primary groups, and effective resource permissions.

### 08 - Service Account Inventory

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=Service Accounts,OU=Corporate,DC=corp,DC=example,DC=test" `
    -Properties Description, Enabled,
        PasswordNeverExpires, ServicePrincipalName |
    Select-Object Name, SamAccountName, Enabled,
        Description, PasswordNeverExpires,
        ServicePrincipalName
```

Managed service accounts will be reviewed separately using applicable Active Directory cmdlets.

### 09 - Password Policy Assessment

```powershell
Get-ADDefaultDomainPasswordPolicy

Get-ADFineGrainedPasswordPolicy -Filter *
```

The completed assessment will review applicable resultant password policies where necessary.

### 10 - NTFS Permission Audit

```powershell
$Path = "C:\CorporateShares\HR"

(Get-Acl -Path $Path).Access |
    Select-Object IdentityReference,
        FileSystemRights,
        AccessControlType,
        IsInherited,
        InheritanceFlags,
        PropagationFlags
```

### 11 - SMB Share Permission Audit

```powershell
Get-SmbShareAccess -Name "HR" |
    Select-Object Name, AccountName,
        AccessControlType, AccessRight
```

### 12 - Separation of Duties Assessment

```powershell
$User = "lab.excess01"

$Groups = @(
    Get-ADPrincipalGroupMembership -Identity $User |
        Select-Object -ExpandProperty Name
)

if (
    ($Groups -contains "SG-HR") -and
    ($Groups -contains "SG-Finance")
) {
    Write-Warning "Potential separation of duties conflict: $User"
}
```

This example represents a proposed fictional conflict rule.

Actual separation of duties findings will require documented business rules, effective access analysis, and exception review.

### 13 - Windows Security Event Audit

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4624,4625,4672,4720,4722,
         4725,4726,4728,4729,4738
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 100 |
    Select-Object TimeCreated, Id,
        MachineName, LevelDisplayName, Message
```

The completed script will document the collection period, queried systems, event limits, and collection errors.

### 14 - Access Certification Export

```powershell
$Certification = [PSCustomObject]@{
    EmployeeID = "EMP001"
    Username = "jcarter"
    Resource = "IT"
    ExistingAccess = "Modify"
    ApprovedAccess = "Modify"
    Decision = "Pending"
    Reviewer = ""
    ReviewDate = ""
}

$Certification | Export-Csv `
    -Path ".\AccessCertificationResults.csv" `
    -NoTypeInformation
```

This is an illustrative pending certification record, not a completed access review.

### 15 - Approved Security Remediation Preview

```powershell
Remove-ADGroupMember `
    -Identity "SG-Finance" `
    -Members "lab.excess01" `
    -WhatIf
```

The WhatIf parameter previews the proposed change without performing the removal.

Actual remediation requires verified findings, documented approval, configuration backups, rollback procedures, and post-remediation testing.

### 16 - Security Audit Report Generation

```powershell
$Findings = Import-Csv `
    -Path ".\SecurityFindingsRegister.csv"

$Findings |
    Group-Object Severity |
    Select-Object Name, Count |
    Export-Csv `
        -Path ".\RiskSummary.csv" `
        -NoTypeInformation
```

The completed script will generate a consolidated audit report using verified assessment and remediation records.

## Planned Automation Input Files

| Filename | Purpose |
|---|---|
| EmployeeIdentityInventory.csv | Approved employee identity baseline |
| ServiceAccountInventory.csv | Approved service account ownership records |
| ApprovedGroupMemberships.csv | Approved security group assignments |
| RBACPermissionMatrix.csv | Approved resource access requirements |
| SeparationOfDutiesMatrix.csv | Approved conflicting access rules |
| TemporaryAccessRegister.csv | Temporary access and expiration records |
| AccessExceptionRegister.csv | Approved security exceptions |
| ApprovedRemediationActions.csv | Authorized corrective actions |

Input files will be validated before processing.

Missing, incomplete, or invalid baseline information will be reported rather than treated as proof of unauthorized access.

## Planned Automation Output Reports

| Filename | Description |
|---|---|
| ADUserInventory.csv | Active Directory user inventory |
| InactiveAccountReport.csv | Potentially inactive account assessment |
| OrphanedAccountReport.csv | Account ownership assessment |
| DisabledAccountReport.csv | Disabled account inventory |
| PrivilegedAccountInventory.csv | Privileged account assessment |
| SecurityGroupAudit.csv | Security group membership audit |
| ExcessivePermissions.csv | Potential excessive access findings |
| ServiceAccountAudit.csv | Service account security assessment |
| PasswordPolicyAudit.csv | Password policy assessment |
| NTFSPermissionAudit.csv | NTFS permission assessment |
| SMBPermissionAudit.csv | SMB permission assessment |
| SeparationOfDutiesReview.csv | Potential conflicting access assignments |
| SecurityEventLogs.csv | Relevant security event records |
| AccessCertificationResults.csv | Access certification decisions |
| SecurityFindingsRegister.csv | Verified security findings and risk ratings |
| RemediationTracking.csv | Approved corrective actions and validation |
| RiskSummary.csv | Security risk classification summary |
| FinalIAMAuditReport.md | Consolidated IAM security audit report |

These are the 18 planned primary evidence reports.

Additional execution logs and validation records may be retained as supporting evidence.

## Security Assessment Scenarios

| Scenario ID | Simulated Condition | Primary Script |
|---|---|---|
| AUD-001 | Inactive employee account | 02-Find-InactiveAccounts.ps1 |
| AUD-002 | Orphaned employee account | 03-Find-OrphanedAccounts.ps1 |
| AUD-003 | Enabled former employee account | 01-Get-ADUserInventory.ps1 |
| AUD-004 | Excessive group membership | 07-Find-ExcessivePermissions.ps1 |
| AUD-005 | Unauthorized privileged account | 05-Get-PrivilegedAccounts.ps1 |
| AUD-006 | Retained departmental access | 06-Get-SecurityGroupAudit.ps1 |
| AUD-007 | Unapproved direct NTFS permission | 10-Get-NTFSPermissionAudit.ps1 |
| AUD-008 | Excessive Full Control permission | 10-Get-NTFSPermissionAudit.ps1 |
| AUD-009 | Separation of duties conflict | 12-Find-SeparationOfDutiesConflicts.ps1 |
| AUD-010 | Missing service account ownership | 08-Get-ServiceAccountInventory.ps1 |
| AUD-011 | Password never expires configuration | 09-Get-PasswordPolicyAudit.ps1 |
| AUD-012 | Expired temporary access | 07-Find-ExcessivePermissions.ps1 |
| AUD-013 | Unauthorized cross-department access | 07-Find-ExcessivePermissions.ps1 |
| AUD-014 | Missing security auditing | 13-Get-SecurityEventAudit.ps1 |
| AUD-015 | Incomplete access certification | 14-Export-AccessCertification.ps1 |

Some scenarios require additional baseline comparisons, audit policy inspection, and manual effective access testing.

## Proposed PowerShell Script Standards

Each completed script will include:

- Script name and description.
- Author information.
- Version information.
- Purpose and usage instructions.
- Required PowerShell modules.
- Required administrative permissions.
- Input parameter validation.
- Structured error handling.
- Meaningful execution messages.
- Appropriate logging.
- Structured report output.
- Security considerations.
- Example execution commands.
- Validation procedures.
- Rollback procedures where applicable.

Read-only auditing scripts will remain separate from scripts that modify security configurations.

## PowerShell Script Header Template

```powershell
<#
.SYNOPSIS
    IAM security assessment automation.

.DESCRIPTION
    Performs an authorized identity security assessment
    within an isolated Active Directory lab.

.AUTHOR
    Almetric Clay

.VERSION
    1.0

.NOTES
    Environment: corp.example.test
    Platform: Windows PowerShell 5.1
    Project: IAM Access Review and Security Audit

.EXAMPLE
    .\ScriptName.ps1

.SECURITY
    Execute only within an authorized environment.
    Review output before publishing.
#>
```

## PowerShell Error Handling Example

```powershell
try {
    Import-Module ActiveDirectory -ErrorAction Stop

    $Users = Get-ADUser -Filter * -ErrorAction Stop

    Write-Host "Identity inventory completed successfully."

    $Users | Select-Object Name, SamAccountName
}
catch {
    Write-Error "Identity inventory failed: $_"
}
```

The completed scripts will record errors without incorrectly reporting incomplete assessments as successful.

## Security Remediation Safeguards

- Validate the target domain before execution.
- Restrict changes to authorized lab resources.
- Validate target account identities.
- Verify the security finding.
- Confirm approved corrective actions.
- Protect required administrative accounts.
- Protect required service accounts.
- Record existing security configurations.
- Prepare rollback procedures.
- Support WhatIf and confirmation where applicable.
- Record all configuration changes.
- Validate approved access after remediation.
- Verify unauthorized access is restricted.
- Review relevant security event logs.
- Document residual security risks.

Account deletion requires separate approval and consideration of retention requirements.

The remediation script will not automatically disable or delete accounts solely because an automated assessment identifies a potential security finding.

## Planned PowerShell Validation Tests

| Test ID | Validation Test | Expected Result | Status |
|---|---|---|---|
| PS-001 | PowerShell syntax validation | No syntax errors | Pending |
| PS-002 | Required module availability | Required modules available | Pending |
| PS-003 | Domain environment validation | Authorized lab domain verified | Pending |
| PS-004 | Active Directory user inventory | Accurate user records collected | Pending |
| PS-005 | Inactive account detection | Potentially inactive accounts identified | Pending |
| PS-006 | Orphaned account detection | Missing ownership records identified | Pending |
| PS-007 | Disabled account inventory | Disabled accounts identified | Pending |
| PS-008 | Privileged account inventory | Privileged identities documented | Pending |
| PS-009 | Nested group membership assessment | Indirect memberships identified | Pending |
| PS-010 | Security group audit | Group memberships collected | Pending |
| PS-011 | Excessive permission detection | Potential unapproved access identified | Pending |
| PS-012 | Service account assessment | Service accounts reviewed | Pending |
| PS-013 | Password policy assessment | Applicable policies documented | Pending |
| PS-014 | NTFS permission audit | Access control entries collected | Pending |
| PS-015 | SMB permission audit | Share permissions collected | Pending |
| PS-016 | Separation of duties assessment | Potential conflicts identified | Pending |
| PS-017 | Security event collection | Applicable events collected | Pending |
| PS-018 | Access certification export | Valid certification records generated | Pending |
| PS-019 | Invalid input handling | Invalid input safely rejected | Pending |
| PS-020 | Missing baseline handling | Assessment flagged as incomplete | Pending |
| PS-021 | Remediation WhatIf validation | No configuration changes performed | Pending |
| PS-022 | Approved remediation execution | Only authorized changes performed | Pending |
| PS-023 | Post-remediation validation | Expected security controls verified | Pending |
| PS-024 | CSV report generation | Accurate structured reports generated | Pending |
| PS-025 | Final audit report generation | Verified results consolidated | Pending |
| PS-026 | Repeat execution validation | No unintended duplicate changes | Pending |
| PS-027 | Rollback procedure validation | Previous approved configuration restored | Pending |
| PS-028 | Protected account validation | Required accounts remain protected | Pending |
| PS-029 | Error logging validation | Execution failures accurately documented | Pending |
| PS-030 | Evidence sanitization validation | Sensitive information excluded | Pending |

## PowerShell Script Testing Workflow

```mermaid
flowchart TD
    A[Develop PowerShell Script]
    A --> B[Review Syntax]
    B --> C[Validate Required Modules]
    C --> D[Validate Lab Environment]
    D --> E[Validate Input Data]
    E --> F[Execute Authorized Test]
    F --> G{Expected Result}
    G -->|No| H[Review Errors and Correct Script]
    H --> B
    G -->|Yes| I[Validate Security Controls]
    I --> J[Document Test Results]
    J --> K[Review and Sanitize Output]
    K --> L[Publish Approved Script and Evidence]
```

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

- PowerShell scripting
- Security automation
- Active Directory administration
- Identity and Access Management
- Identity Governance and Administration
- Governance, Risk, and Compliance
- Identity inventory automation
- Inactive account detection
- Account ownership assessment
- Privileged access auditing
- Security group auditing
- Service account governance
- NTFS permission auditing
- SMB permission auditing
- Separation of duties assessment
- Access certification
- Windows security event analysis
- Structured error handling
- CSV data processing
- Automated security reporting
- Security remediation
- Change management
- Security control validation

## Security and Privacy

All scripts will be developed and tested within an authorized and isolated virtual lab environment.

All employee identities, business resources, organizational records, and security scenarios are fictional.

The following information will not be embedded in scripts or published:

- Plaintext passwords
- Authentication credentials
- Authentication tokens
- Private cryptographic keys
- Product activation keys
- Real employee information
- Sensitive personal information
- Confidential organizational records

Scripts will use appropriate authentication mechanisms and least privilege wherever possible.

All scripts, execution results, and public reports will be reviewed and sanitized before publication.

## Script Development Progress

| Category | Planned | Completed |
|---|---|---|
| Identity inventory and account assessment | 4 | 0 |
| Privileged access and security group auditing | 3 | 0 |
| Service account and password policy assessment | 2 | 0 |
| Resource permissions and separation of duties | 3 | 0 |
| Security monitoring and access certification | 2 | 0 |
| Security remediation and reporting | 2 | 0 |
| Total | 16 | 0 |

## References

- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Active Directory PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft SMB Share PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/smbshare/)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - PowerShell automation requirements have been established.

Individual PowerShell scripts will be developed, tested, validated, documented, and uploaded during hands-on implementation.

The command examples in this README are illustrative and do not represent completed or tested automation scripts.

## Navigation

- [Return to Project 4](../README.md)
- [IAM Security Audit Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Implementation Screenshots](../screenshots/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Automate the assessment. Identify the risk. Validate the remediation.**
