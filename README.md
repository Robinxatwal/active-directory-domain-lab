# Active Directory Domain Lab on Windows Server 2025

A single-server Active Directory domain built in a VirtualBox VM: a new forest, organizational units, security groups, users, and a Group Policy applied to one OU only.

## What this is

Windows Server 2025 promoted to a domain controller for a new forest, `corp.local`. I then modeled a small company: separate OUs for Sales, IT, and Guest, a security group in two of them, one user per OU, and a policy that applies only to Sales.

## Environment

| Item | Detail |
|---|---|
| Host | Windows laptop running Oracle VirtualBox |
| Guest OS | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| VM resources | 4 GB RAM, 60 GB dynamically allocated disk |
| Networking | NAT, static IPv4 10.0.2.15/24, gateway 10.0.2.2, DNS 127.0.0.1 |
| Roles | Active Directory Domain Services, DNS Server, Group Policy Management |
| Domain | `corp.local` (NetBIOS name `CORP`), Windows2025Domain functional level |

## What I did

1. Created the VM and installed Windows Server 2025 from the evaluation ISO.
2. Gave the server a static IPv4 address, which a domain controller requires.
3. Installed the AD DS role with Server Manager.
4. Promoted the server to a domain controller by creating a new forest, `corp.local`.
5. Created three OUs (Sales, IT, Guest) and two global security groups (Sales-Team, IT-Admins).
6. Created three users, one per OU, and added them to their groups.
7. Created a Group Policy, `Sales-Restrict-ControlPanel`, that hides the Control Panel and linked it to the Sales OU only.
8. Verified the result in Active Directory Users and Computers, Group Policy Management, and PowerShell.

## Key commands

```powershell
# Create the OUs
"Sales","IT","Guest" | ForEach-Object { New-ADOrganizationalUnit $_ -Path "DC=corp,DC=local" }

# Groups
New-ADGroup -Name "Sales-Team" -GroupScope Global -Path "OU=Sales,DC=corp,DC=local"
New-ADGroup -Name "IT-Admins"  -GroupScope Global -Path "OU=IT,DC=corp,DC=local"

# Users (the password is set separately and not stored in this repo)
New-ADUser asales -Path "OU=Sales,DC=corp,DC=local" -AccountPassword $pw -Enabled $true

# Group membership
Add-ADGroupMember -Identity "Sales-Team" -Members asales
Add-ADGroupMember -Identity "IT-Admins"  -Members sadmin

# Group Policy: hide Control Panel, link to Sales only
New-GPO -Name "Sales-Restrict-ControlPanel"
Set-GPRegistryValue -Name "Sales-Restrict-ControlPanel" `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
  -ValueName NoControlPanel -Type DWord -Value 1
New-GPLink -Name "Sales-Restrict-ControlPanel" -Target "OU=Sales,DC=corp,DC=local"

# Verify
Get-ADDomain | Select Name,DNSRoot,DomainMode,Forest
Get-ADUser -Filter * | Select Name,SamAccountName,Enabled
```

## Verification

- `Get-ADDomain` returns `corp.local` at the Windows2025Domain functional level.
- Server Manager shows AD DS and DNS healthy.
- Active Directory Users and Computers shows the Sales OU containing its user and security group.
- Group Policy Management shows `Sales-Restrict-ControlPanel` linked to the Sales OU, enabled, with the link enabled.

Screenshots are in `screenshots/`.

## What I'd add next

- Rename the server to match its VM name (it still has the auto-generated Windows name).
- Add a Windows 11 client VM on an internal network, join it to `corp.local`, and log in as the Sales user to confirm the policy takes effect.
- Add a second domain controller and check replication.
- Script user creation from a CSV file.
- Add password policy and account lockout settings through a domain-level GPO.

See `troubleshooting-writeup.md` for the problems I ran into and how I resolved them.

