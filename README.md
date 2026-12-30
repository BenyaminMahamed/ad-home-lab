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
- Renamed the server and set a static IP
- Promoted DC01 to domain controller for `lab.internal`
- Created a `Staff` organisational unit, a test user and an `IT Support` group
- Practised account support tasks: see [Ticket 001](tickets/001-account-tasks.md)

## Problems I hit

| Problem | Cause | Fix |
|---|---|---|
| Server kept its default `WIN-` name | The rename had not been applied | Ran `Rename-Computer -NewName "DC01" -Restart` in PowerShell and checked with `hostname` |
| Internal Network was not listed in VirtualBox | The option did not appear in the settings window | Shut down the VM and ran `VBoxManage modifyvm "DC01" --nic1 intnet --intnet1 lab` on the host |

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
