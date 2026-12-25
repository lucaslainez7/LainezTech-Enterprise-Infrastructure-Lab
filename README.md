
# LainezTech | Enterprise IT Infrastructure & Security Lab

## Project Overview

Designed and deployed a simulated enterprise IT infrastructure environment in Microsoft Azure to develop hands-on experience in systems administration, cloud computing, networking, identity management, and cybersecurity.

The environment simulates a company with four departments and eight employees, implementing centralized authentication, departmental access controls, and security policies.

## Technologies Used

- Microsoft Azure
- Windows Server 2025 Datacenter
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Group Policy Objects (GPO)
- Role-Based Access Control (RBAC)
- NTFS and SMB File Sharing
- PowerShell
- Azure Virtual Network
- Azure Bastion

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Cloud Provider | Microsoft Azure |
| Region | North Central US |
| Domain Controller | DC01 |
| Member Server | MEMBER01 |
| Domain | laineztech.test |
| Operating System | Windows Server 2025 |
| Virtual Network | LainezTech-VNet |
| Subnet | 10.0.0.0/24 |
| Domain Controller IP | 10.0.0.4 |


## Network Architecture

```mermaid
flowchart TD
    A[Administrator] --> B[Azure Bastion]

    subgraph Azure[Microsoft Azure]
        B
        subgraph VNet[LainezTech-VNet - 10.0.0.0/24]
            DC[DC01 - 10.0.0.4<br>Active Directory, DNS, GPO and File Shares]
            M[MEMBER01<br>Windows Server 2025]
            DC <--> M
            DC --> IT[IT Department]
            DC --> HR[Human Resources]
            DC --> F[Finance Department]
            DC --> S[Sales Department]
        end
        B --> DC
        B --> M
    end
```

## Active Directory Management

- Deployed and configured Active Directory Domain Services.
- Created eight simulated employee accounts.
- Organized employees into departmental organizational units.
- Created four departmental security groups.
- Configured group-based resource permissions.
- Successfully joined MEMBER01 to the Active Directory domain.

## Enterprise Departments

| Department | Security Group |
|---|---|
| Information Technology | IT-Users |
| Human Resources | HR-Users |
| Finance | Finance-Users |
| Sales | Sales-Users |

## Security Implementation

- Configured Role-Based Access Control.
- Configured departmental NTFS and SMB permissions.
- Implemented the principle of least privilege through group-based permissions.
- Configured secure remote access using Azure Bastion.
- Deployed virtual machines without public IP addresses.
- Implemented centralized endpoint security policies.

## Group Policy Management

Created and applied the LainezTech-Workstation-Security Group Policy.

Configured security settings:
- Automatic session locking after 10 minutes of inactivity.
- Hide the last signed-in username.
- Require Ctrl + Alt + Delete at sign-in.

Verified Group Policy application using PowerShell and gpresult.

## Troubleshooting and Verification

- Resolved Azure subscription deployment restrictions.
- Troubleshot virtual machine connectivity and DNS resolution.
- Resolved Active Directory domain-joining issues.
- Verified domain membership.
- Verified Group Policy application.
- Confirmed configured security settings.

## Validation Status

Domain membership and Group Policy application were successfully verified. Departmental access permissions were configured, but end-user authorization testing remains pending.

## Skills Demonstrated

- Windows Server Administration
- Cloud Infrastructure
- Identity and Access Management
- Network Troubleshooting
- Active Directory Administration
- Endpoint Security
- PowerShell
- Enterprise IT Support
- Access Control Management

## Future Enhancements

- Complete departmental permission testing.
- Implement centralized security event monitoring.
- Automate employee onboarding with PowerShell.
- Implement backup and disaster recovery.
- Expand endpoint security monitoring.

## Author

Lucas Lainez

Computer Science | Chicago State University

CompTIA Security+ Certified

