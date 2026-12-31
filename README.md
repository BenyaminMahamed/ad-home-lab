# Active Directory and Entra ID Home Lab

A lab for practising IT support and account administration, both on-premises (Windows Server) and in the cloud (Microsoft Entra ID). Work in progress.

## Environment

### On-premises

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

### Cloud

| Item | Detail |
|---|---|
| Service | Microsoft Entra ID Free (personal test tenant) |
| Managed in | Azure portal |

## Completed

- Installed Windows Server in a virtual machine
- Renamed the server and set a static IP
- Promoted DC01 to domain controller for `lab.internal`
- Created a `Staff` organisational unit, a test user and an `IT Support` group
- Created a test user and an `IT Support` security group in Entra ID
- Reset, disabled and re-enabled accounts on both platforms
- Checked the Entra ID audit log to confirm each change

## Tickets

| Ticket | Platform |
|---|---|
| [001: User account tasks](tickets/001-account-tasks.md) | Active Directory |
| [002: User account tasks in Entra ID](tickets/002-entra-account-tasks.md) | Microsoft Entra ID |

## Problems I hit

| Problem | Cause | Fix |
|---|---|---|
| Server kept its default `WIN-` name | The rename had not been applied | Ran `Rename-Computer -NewName "DC01" -Restart` in PowerShell and checked with `hostname` |
| Internal Network was not listed in VirtualBox | The option did not appear in the settings window | Shut down the VM and ran `VBoxManage modifyvm "DC01" --nic1 intnet --intnet1 lab` on the host |
| Temporary password was visible in a screenshot | The reset panel shows it on screen | Reset the password again and published only a cropped image |

## Screenshots

### Network
![Internal network](screenshots/01-network.png)

### Server name and IP
![Server IP](screenshots/02-server-ip.png)

### Server roles
![Server roles](screenshots/03-server-roles.png)

## Planned

- Set up DHCP
- Join a Windows client to the domain
- Apply Group Policy
- Bulk-create users with PowerShell
- Automate backups and test a restore
- Log support tickets in GLPI

All users and data in this lab are fictitious.
