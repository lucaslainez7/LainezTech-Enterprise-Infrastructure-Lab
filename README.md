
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

## Project Screenshots

### Azure Virtual Machine Deployment
<img width="1466" height="819" alt="Screenshot 2026-12-25 at 1 11 28 PM" src="https://github.com/user-attachments/assets/32fc121b-8d7d-4de6-bc5a-e7bf8efb924d" />

### Azure Network Configuration
<img width="1470" height="835" alt="Screenshot 2026-12-25 at 1 13 23 PM" src="https://github.com/user-attachments/assets/bf31d5fc-6d77-4fc3-91f1-f82c9107e30a" />

### Active Directory Administration
<img width="1470" height="831" alt="Screenshot 2026-12-25 at 1 15 12 PM" src="https://github.com/user-attachments/assets/cb020d57-5e05-4b75-b77c-b730f37cebf6" />


<img width="1470" height="832" alt="Screenshot 2026-12-25 at 1 16 08 PM" src="https://github.com/user-attachments/assets/403029ca-0375-4a77-ab5e-9f6f75d5b99f" />



<img width="1470" height="832" alt="Screenshot 2026-12-25 at 1 16 44 PM" src="https://github.com/user-attachments/assets/9e0b46b8-8245-414a-ba05-0d5a26e231e3" />


<img width="1470" height="830" alt="Screenshot 2026-12-25 at 1 17 15 PM" src="https://github.com/user-attachments/assets/5ac671d6-8e7c-4759-86d1-44af3bdf474d" />



<img width="1470" height="832" alt="Screenshot 2026-12-25 at 1 17 31 PM" src="https://github.com/user-attachments/assets/2c854cd5-1a97-44cb-9872-c7d11814fa2f" />


<img width="1463" height="828" alt="Screenshot 2026-12-25 at 1 18 54 PM" src="https://github.com/user-attachments/assets/a8a5f226-7dff-4726-992f-a01f4e001f41" />


<img width="1470" height="831" alt="Screenshot 2026-12-25 at 1 18 07 PM" src="https://github.com/user-attachments/assets/c47d6f0d-10fc-43d5-88ec-c507ea39ace0" />




<img width="1470" height="828" alt="Screenshot 2026-12-25 at 1 19 36 PM" src="https://github.com/user-attachments/assets/43e49b70-5838-4502-a7d7-cadd06275b20" />



### Group Policy Deployment
<img width="1461" height="824" alt="Screenshot 2026-12-25 at 1 21 11 PM" src="https://github.com/user-attachments/assets/dbb9561b-3a5e-44a4-9386-0f2208bff116" />



### Security Policy Configuration
<img width="1470" height="830" alt="Screenshot 2026-12-25 at 1 22 42 PM" src="https://github.com/user-attachments/assets/5894b91d-2b4d-4d66-9ef7-b071c9fa7ab4" />




<img width="1470" height="830" alt="Screenshot 2026-12-25 at 1 23 06 PM" src="https://github.com/user-attachments/assets/db84bdbc-2486-4bb3-86a0-27e0280da863" />




### Domain Membership and Policy Vertification 
<img width="1470" height="828" alt="Screenshot 2026-12-25 at 1 27 01 PM" src="https://github.com/user-attachments/assets/b09f12d8-0ea6-40df-a218-ebe20c8515bf" />
<img width="1470" height="830" alt="Screenshot 2026-12-25 at 1 26 03 PM" src="https://github.com/user-attachments/assets/dc6617e5-973f-4d2b-869b-29670a7d2c9e" />
<img width="1470" height="828" alt="Screenshot 2026-12-25 at 1 23 23 PM" src="https://github.com/user-attachments/assets/b94bc100-c7fb-42d0-9d7a-2f32e397c7c0" />













