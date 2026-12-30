# Active Directory Home Lab

A Windows Server lab for practising IT support and Active Directory administration. Work in progress.

## Environment

| Item | Detail |
|---|---|
| Host | Windows 11 Home laptop |
| Hypervisor | Oracle VirtualBox 7.2 |
| Server | Windows Server 2025 Standard (Evaluation) |
| Server name | DC01 |
| Domain | lab.internal |
| Roles | Active Directory Domain Services, DNS |
| Network | VirtualBox internal network (`lab`), isolated |
| Server IP | 192.168.10.10 /24 (static) |

## Completed

- Installed Windows Server in a virtual machine
- Set up DC01 as the domain controller for `lab.internal`
- Created a `Staff` organisational unit
- Created a test user and an `IT Support` security group
- Reset the user's password
- Disabled and re-enabled the account
- Added the user to the security group

## Planned

- Join a Windows client to the domain
- Apply Group Policy
- Bulk-create users with PowerShell
- Automate backups and test a restore
- Log support tickets in GLPI

All users and data in this lab are fictitious.
