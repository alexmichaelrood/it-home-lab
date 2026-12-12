# Windows Server & Active Directory Lab

**Status:** In progress

## Goal
Build a small Windows domain from scratch in a virtual lab, then practice everyday admin work: organizing accounts into OUs, creating users, and managing access with security groups.

## Environment
- **Host:** Oracle VirtualBox
- **Server:** Windows Server 2022 Standard Evaluation (Desktop Experience), named `DC01`
- **Network:** two adapters, NAT for internet access and a private internal network for the lab, with a static IP of `192.168.50.10/24`
- **Domain:** `lab.local`

![VirtualBox window showing the Windows Server 2022 VM](screenshots/01-vm-overview.png)

## What I built
1. Installed Windows Server 2022 in a VM and renamed it `DC01`
2. Set a static IP on the private adapter and pointed the server's DNS at itself
3. Installed the Active Directory Domain Services and DNS roles and promoted the server to a domain controller for `lab.local`
4. Created an OU structure: a `Company` OU containing `IT`, `HR`, `Sales`, and `Groups`
5. Created six test users with PowerShell, two per department, each in the correct OU
6. Created global security groups (`GG-IT`, `GG-HR`, `GG-Sales`) and added each department's users to its group

Key commands:

```powershell
Rename-Computer -NewName "DC01"
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.50.10 -PrefixLength 24
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -InstallDns
New-ADOrganizationalUnit -Name "Company" -Path "DC=lab,DC=local"
New-ADGroup -Name "GG-IT" -GroupScope Global -GroupCategory Security -Path "OU=Groups,OU=Company,DC=lab,DC=local"
```

## Results

**Domain structure in Active Directory Users and Computers**

![AD tree showing the Company OU and its sub-OUs](screenshots/02-ad-tree-overview.png)

**Security groups in the Groups OU**

![Groups OU showing GG-IT, GG-HR, and GG-Sales](screenshots/03-groups-ou.png)

**Members of the GG-IT group**

![GG-IT group properties with the Members tab open](screenshots/04-gg-it-members.png)

**Verifying all user accounts are enabled**

![PowerShell output showing all six users with Enabled set to True](screenshots/05-users-enabled-check.png)

## Troubleshooting

**Problem:** Creating the users failed with the error "The password does not meet the length, complexity, or history requirement of the domain."

**What I found:** My test password was too short for the domain's password policy. Rerunning the script then gave "The specified account already exists," which showed that Active Directory had created the accounts anyway, but left them disabled with no password set.

**Fix:** I reset the password on each account with `Set-ADAccountPassword`, enabled them with `Enable-ADAccount`, and confirmed with `Get-ADUser` that every account showed `Enabled : True`.

**Takeaway:** A failed command can still leave partial results behind, so I check the actual state of the system before retrying.

## What I learned
- How OUs and security groups keep a domain organized and how access gets assigned through groups
- That domain controllers enforce a password policy on every new account
- How to check my work with PowerShell queries, not just assume a command worked

## What's next
- Install and configure DHCP
- Join a Windows 11 VM to the domain
- Practice Group Policy
