# IAM Access Review and Security Audit Architecture

## Overview

This folder contains the proposed technical architecture, identity governance model, access certification workflows, risk assessment methodology, and security remediation design for my IAM Access Review and Security Audit project.

The architecture supports a simulated enterprise environment designed to demonstrate identity governance, access control assessment, security auditing, and continuous access improvement.

## Architecture Objectives

- Establish a centralized identity governance environment.
- Review employee identities and account ownership.
- Validate approved security group memberships.
- Identify inactive and orphaned accounts.
- Detect excessive access permissions.
- Review privileged account assignments.
- Support periodic access certification.
- Evaluate separation of duties.
- Automate security auditing.
- Assess identity-related security risks.
- Implement approved security remediation.
- Maintain administrative accountability.
- Support governance and compliance reporting.

## Lab Infrastructure

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Network Address | 192.168.75.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |
| Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.75.10 |
| Client Workstation | CL01 |
| Client IP Address | 192.168.75.20 |
| DNS Server | 192.168.75.10 |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Directory Services | Active Directory Domain Services |
| Automation Platform | Windows PowerShell 5.1 |
| Security Monitoring | Windows Event Viewer |
| File System | NTFS |
| File Sharing | SMB |

The lab will reuse the infrastructure established in Project 01 and the identity and permission configurations developed in Projects 02 and 03.

File services will be hosted on DC01 for educational purposes only. Production environments should use appropriate infrastructure separation.

## Planned Architecture Deliverables

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-IAM-Audit-Architecture.png | Enterprise IAM security audit architecture | Pending |
| 02 | 02-Identity-Governance-Model.png | Identity governance and administrative responsibilities | Pending |
| 03 | 03-Access-Certification-Workflow.png | Employee access review and certification process | Pending |
| 04 | 04-Security-Risk-Assessment.png | Identity security risk assessment model | Pending |
| 05 | 05-Security-Remediation-Workflow.png | Security finding remediation and validation | Pending |

## Enterprise IAM Audit Architecture

```mermaid
flowchart TD
    A[VMware Workstation Pro]
    A --> B[VMnet2 Host-Only Network]
    B --> C[DC01 Windows Server 2022]
    B --> D[CL01 Windows 11 Pro]
    C --> E[Active Directory Domain Services]
    C --> F[NTFS and SMB Resources]
    C --> G[Windows Security Event Logs]
    E --> H[Identity and Group Inventory]
    F --> I[Resource Permission Inventory]
    G --> J[Security Event Analysis]
    H --> K[PowerShell Security Auditing]
    I --> K
    J --> K
    D --> L[Employee Access Validation]
    L --> M[IAM Access Review]
    K --> M
    M --> N[Access Certification]
    N --> O[Security Risk Assessment]
    O --> P[Approved Remediation]
    P --> Q[Post-Remediation Validation]
    Q --> R[Final Security Audit Report]
```

## Active Directory Organizational Unit Structure

```text
corp.example.test
|
|-- Corporate
|   |
|   |-- Users
|   |   |-- IT
|   |   |-- HR
|   |   |-- Finance
|   |   |-- Operations
|   |   |-- Sales
|   |   |-- Management
|   |   |-- HelpDesk
|   |
|   |-- Computers
|   |-- Security Groups
|   |-- Service Accounts
|   |-- Disabled Users
```

The organizational unit structure will remain consistent with the previous IAM projects.

## Identity Governance Model

| Governance Role | Responsibility |
|---|---|
| Human Resources | Maintain employee identity and employment records |
| Department Manager | Validate employee business access requirements |
| Resource Owner | Approve or reject access to assigned resources |
| IAM Administrator | Manage identity lifecycle and security group assignments |
| System Administrator | Maintain systems and resource permission configurations |
| Security Analyst | Identify security risks and assess access control effectiveness |
| Security Auditor | Independently review controls and supporting evidence |
| Risk Owner | Approve risk treatment and documented exceptions |

All governance roles and approvals are simulated within the educational lab.

## Identity Governance Architecture

```mermaid
flowchart TD
    A[Human Resources Records]
    A --> B[Employee Identity Inventory]
    B --> C[Department Manager Review]
    C --> D[Resource Owner Review]
    D --> E[IAM Access Certification]
    E --> F[Security Analyst Assessment]
    F --> G{Security Risk Identified}
    G -->|No| H[Certify Existing Access]
    G -->|Yes| I[Risk Owner Review]
    I --> J[Approved Remediation]
    J --> K[IAM or System Administrator]
    K --> L[Independent Validation]
    H --> M[Security Audit Records]
    L --> M
```

## Fictional Employee Identity Inventory

| Employee ID | Employee Name | Username | Department | Security Group |
|---|---|---|---|---|
| EMP001 | James Carter | jcarter | IT | SG-IT |
| EMP002 | Sarah Mitchell | smitchell | HR | SG-HR |
| EMP003 | Michael Brooks | mbrooks | Finance | SG-Finance |
| EMP004 | Jessica Morgan | jmorgan | Operations | SG-Operations |
| EMP005 | David Wilson | dwilson | Sales | SG-Sales |
| EMP006 | Ashley Parker | aparker | Management | SG-Management |
| EMP007 | Robert Davis | rdavis | Help Desk | SG-HelpDesk |

All employee identities are fictional.

## Proposed Security Assessment Accounts

| Account | Simulated Condition | Review Objective |
|---|---|---|
| lab.inactive01 | Potentially inactive account | Evaluate inactivity and business need |
| lab.orphan01 | Missing ownership record | Verify account ownership |
| lab.former01 | Former employee account remains enabled | Validate offboarding controls |
| lab.excess01 | Excessive group membership | Validate least privilege |
| lab.privileged01 | Unapproved privileged access | Review administrative privileges |
| lab.transfer01 | Retained previous departmental access | Validate role change procedures |
| lab.temporary01 | Expired temporary access | Validate access expiration |
| svc.lab01 | Missing service account ownership | Review service account governance |

These accounts are proposed test identities and have not yet been created.

Privileged test accounts will be restricted to the isolated lab and reviewed promptly after testing.

## IAM Security Audit Data Sources

| Data Source | Information Collected |
|---|---|
| Active Directory Users | Account names, status, ownership, and logon attributes |
| Active Directory Groups | Group scope, membership, and nesting |
| HR Employee Inventory | Employment status and department assignments |
| Approved RBAC Matrix | Authorized resource permissions |
| NTFS Access Control Lists | File and folder permissions |
| SMB Share Permissions | Network share access assignments |
| Windows Security Logs | Authentication and account management events |
| Group Policy | Password and security auditing policies |
| Access Request Records | Approved business access requirements |
| Access Certification Records | Resource owner access decisions |
| Remediation Records | Corrective actions and validation results |

## Security Audit Data Flow

```mermaid
flowchart LR
    A[Active Directory] --> E[PowerShell Collection]
    B[NTFS and SMB] --> E
    C[Windows Security Logs] --> E
    D[Approved Access Records] --> F[Access Comparison]
    E --> F
    F --> G[Security Findings]
    G --> H[Risk Assessment]
    H --> I[Access Certification]
    I --> J[Approved Remediation]
    J --> K[Validation]
    K --> L[Sanitized Audit Evidence]
```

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

These frequencies are proposed lab policies rather than universal compliance requirements.

## Account Inactivity Assessment

The proposed inactivity threshold is 90 days.

Account inactivity assessments will consider:

- Account creation date.
- Account enabled or disabled status.
- LastLogonDate and lastLogonTimestamp attributes.
- Available non-replicated lastLogon information.
- Employee employment status.
- Account ownership.
- Approved business justification.
- Service account requirements.
- Supporting authentication records.

Replicated logon attributes may not represent the most recent authentication activity.

Missing logon information does not automatically establish that an account is orphaned or inactive.

No account will be disabled or deleted solely based on automated inactivity detection.

## Access Certification Workflow

```mermaid
flowchart TD
    A[Initiate Scheduled Access Review]
    A --> B[Collect Current Identity Inventory]
    B --> C[Collect Current Resource Permissions]
    C --> D[Compare Against Approved Access Matrix]
    D --> E[Department Manager Review]
    E --> F[Resource Owner Review]
    F --> G{Certification Decision}
    G -->|Certify| H[Retain Approved Access]
    G -->|Modify| I[Request Permission Adjustment]
    G -->|Revoke| J[Request Access Removal]
    G -->|Investigate| K[Collect Additional Evidence]
    G -->|Exception| L[Document Approved Exception]
    K --> F
    I --> M[Obtain Remediation Approval]
    J --> M
    M --> N[Implement Corrective Action]
    N --> O[Validate Effective Access]
    H --> P[Record Certification Decision]
    L --> P
    O --> P
    P --> Q[Generate Access Review Report]
```

## Access Certification Decision Model

| Decision | Required Action |
|---|---|
| Certify | Retain approved access |
| Modify | Adjust access to approved requirements |
| Revoke | Remove unnecessary access after approval |
| Investigate | Obtain additional supporting information |
| Exception | Document approved exception and expiration |
| Pending | Track incomplete review |

## Privileged Access Review Scope

The following privileged groups and access assignments will be reviewed where applicable:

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
- Client workstation local administrator memberships

The review will evaluate direct memberships, nested memberships, account ownership, business justification, and applicable delegated permissions.

Membership in privileged groups will not be automatically removed without validation and approval.

## Security Risk Assessment Architecture

Risk Score = Likelihood x Impact

### Risk Assessment Matrix

| Likelihood / Impact | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 - Almost Certain | 5 | 10 | 15 | 20 | 25 |
| 4 - Likely | 4 | 8 | 12 | 16 | 20 |
| 3 - Possible | 3 | 6 | 9 | 12 | 15 |
| 2 - Unlikely | 2 | 4 | 6 | 8 | 10 |
| 1 - Rare | 1 | 2 | 3 | 4 | 5 |

### Risk Classification

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

### Risk Assessment Examples

| Simulated Finding | Likelihood | Impact | Score | Severity |
|---|---|---|---|---|
| Inactive standard user account | 3 | 3 | 9 | Medium |
| Enabled former employee account | 4 | 4 | 16 | High |
| Unauthorized Domain Admin membership | 4 | 5 | 20 | Critical |
| Excessive departmental permissions | 3 | 4 | 12 | High |
| Missing service account ownership | 3 | 3 | 9 | Medium |
| Minor documentation deficiency | 2 | 2 | 4 | Low |

These scores are illustrative examples, not actual assessment findings.

Actual risk ratings will depend on verified evidence and the simulated business environment.

## Risk Treatment Options

| Treatment | Description |
|---|---|
| Mitigate | Implement controls to reduce risk |
| Avoid | Eliminate the activity creating the risk |
| Transfer | Allocate applicable risk through an approved arrangement |
| Accept | Document authorized acceptance of residual risk |

## Security Remediation Architecture

```mermaid
flowchart TD
    A[Identify Potential Security Finding]
    A --> B[Verify Finding and Supporting Evidence]
    B --> C[Assess Security Impact]
    C --> D[Assign Risk Severity]
    D --> E[Develop Corrective Action Plan]
    E --> F[Obtain Simulated Approval]
    F --> G[Record Existing Configuration]
    G --> H[Prepare Rollback Plan]
    H --> I[Implement Approved Remediation]
    I --> J[Perform Post-Remediation Testing]
    J --> K{Control Effective}
    K -->|No| L[Review Corrective Action]
    L --> E
    K -->|Yes| M[Assess Residual Risk]
    M --> N[Document Finding Closure]
    N --> O[Update Final Audit Report]
```

## Proposed Remediation Actions

| Security Condition | Proposed Corrective Action |
|---|---|
| Inactive account | Verify business need and disable if approved |
| Orphaned account | Establish ownership or initiate approved removal |
| Former employee account | Disable account and revoke remaining access |
| Excessive group membership | Remove unapproved group membership |
| Unauthorized privileged access | Revoke unapproved elevated permissions |
| Retained departmental access | Remove permissions from previous role |
| Direct user permission assignment | Replace with approved group-based access where appropriate |
| Excessive Full Control | Reduce permissions to approved access level |
| Separation of duties conflict | Adjust conflicting role assignments |
| Expired temporary access | Revoke expired access |
| Missing service account ownership | Assign an approved account owner |
| Missing security auditing | Configure applicable audit policies |

Account deletion will require separate approval and consideration of retention requirements.

Remediation will include configuration backups, change documentation, rollback procedures, and post-remediation testing.

## Security Audit Evidence Architecture

```text
Identity and Permission Collection
                |
                v
        Original Audit Records
                |
                v
        Security Risk Assessment
                |
                v
        Access Certification
                |
                v
        Approved Remediation
                |
                v
        Post-Remediation Evidence
                |
                v
        Sanitization and Review
                |
                v
        Public GitHub Evidence
```

Original audit records will be retained securely.

Only reviewed and sanitized evidence will be uploaded to the public GitHub repository.

## Architecture Validation Matrix

| Test ID | Validation Test | Expected Result | Status |
|---|---|---|---|
| ARCH-001 | Virtual network isolation | Lab network remains isolated | Pending |
| ARCH-002 | Domain controller connectivity | DC01 reachable within lab | Pending |
| ARCH-003 | Client domain membership | CL01 joined to CORP domain | Pending |
| ARCH-004 | DNS functionality | Internal domain resolution successful | Pending |
| ARCH-005 | Active Directory availability | Directory services operational | Pending |
| ARCH-006 | Organizational unit structure | Approved OUs available | Pending |
| ARCH-007 | Employee identity inventory | Fictional identities documented | Pending |
| ARCH-008 | Security group inventory | Approved groups documented | Pending |
| ARCH-009 | RBAC permission baseline | Approved access matrix available | Pending |
| ARCH-010 | PowerShell module availability | Required modules operational | Pending |
| ARCH-011 | Security audit configuration | Applicable auditing configured | Pending |
| ARCH-012 | Access certification workflow | Simulated approval process documented | Pending |
| ARCH-013 | Risk assessment methodology | Risk scoring model established | Pending |
| ARCH-014 | Remediation workflow | Corrective action and rollback documented | Pending |
| ARCH-015 | Evidence protection | Public evidence sanitized | Pending |

## Security Framework Alignment

This educational architecture explores security practices associated with:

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

## Skills Being Developed

- IAM architecture design
- Identity Governance and Administration
- Governance, Risk, and Compliance
- Active Directory security architecture
- Identity lifecycle management
- Access certification
- Privileged account assessment
- Security group auditing
- Resource permission assessment
- Security risk assessment
- Risk treatment planning
- Separation of duties
- Least privilege enforcement
- Security remediation
- Change management
- Security evidence management
- Technical architecture documentation

## Security and Privacy

All architecture components, employee identities, security scenarios, and organizational records are intended for an authorized and isolated educational lab.

Passwords, authentication credentials, authentication tokens, private cryptographic keys, product activation keys, and sensitive personal information will not be published.

## References

- [Microsoft Active Directory PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-30 Risk Assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - Architecture documentation is being established.

Individual architecture diagrams, infrastructure validation, and security assessment activities will be completed during hands-on implementation.

## Navigation

- [Return to Project 4](../README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Govern the identities. Evaluate the access. Reduce the risk.**
