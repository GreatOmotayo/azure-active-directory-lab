# Enterprise Active Directory Deployment — OU-Based GPO Management on Azure

Built a full Active Directory identity backbone from scratch on Windows Server 2025 — domain controller promotion, department-based OU structure, AGDLP security groups, and centrally enforced Group Policy — running entirely on Azure free-tier infrastructure.

🎥 **[Watch the full walkthrough](https://www.loom.com/share/92bd0b699ba040a58b7fe0c02221a044)**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2025-0078D4?style=flat&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-blue?style=flat)
![Group Policy](https://img.shields.io/badge/Group_Policy-blue?style=flat)
![Cost](https://img.shields.io/badge/Cost-%240_Free_Tier-success?style=flat)

| | |
|---|---|
| **Time invested** | 3–5 hours |
| **Cost** | $0 — Azure free tier + 180-day Windows Server evaluation |
| **Certification alignment** | CompTIA Network+ · Security+ · Azure Administrator |
| **Roles this demonstrates** | IT Support · Sysadmin · Cloud Engineer · Security Analyst |

## Overview

This lab stands up a working identity and access management system from nothing — a domain controller, a department-based structure for organizing users and machines, group-based access control, and centrally enforced security policy. The result is a small but complete model of how enterprise Windows environments manage who can access what.

I built this specifically to get hands-on with the identity layer that sits underneath most cloud access control models. The OU, group, and policy concepts here carry over directly into how Microsoft Entra ID structures access in hybrid and cloud-only environments, which is where I'm applying this next.

| Where this shows up | What I practiced |
|---|---|
| Help desk / IT support | Resetting passwords, unlocking accounts, and changing group membership — day-to-day identity administration |
| Systems administration | Structuring OUs and writing GPOs that apply consistently across an organization instead of per-machine |
| Cloud engineering | The same group- and policy-based access model that Entra ID uses in the cloud |
| Security | Diagnosing why a policy wasn't applying by checking object placement first, not just the policy itself |

## Architecture

![Active Directory architecture diagram](./architecture-diagram.svg)

The domain controller runs AD DS and DNS for the `lab.local` forest. Four department OUs each hold a security group and a user; the IT OU has a GPO linked directly to it enforcing password, lockout, and removable-storage policy. New computer objects land in the default Computers OU and must be explicitly moved into IT before the GPO applies.

## What was built

- Promoted a Windows Server 2025 VM to a Domain Controller, standing up a new AD forest and domain (`lab.local`)
- Designed and created a 5-OU structure (IT, Finance, HR, Sales, Computers) to mirror real departmental boundaries
- Created AGDLP-model security groups per department and assigned users via role-based membership rather than individual access grants
- Built and linked a GPO (`IT Security Policy`) enforcing 12-character minimum password length, complexity requirements, a 15-minute inactivity lockout, and full removable-storage denial
- Joined a second VM to the domain, diagnosed and resolved a DNS resolution failure between client and DC, and verified domain authentication end to end
- Implemented and tested the top help-desk operations: password resets with forced change-at-login, account unlocks, and account disablement for offboarding
- Wrote PowerShell-based audit queries for inactive accounts and group membership reporting

## Tech stack

- Windows Server 2025 Datacenter (Gen2, 180-day evaluation)
- Azure Free Account — Standard_B2s VM (2 vCPU, 4GB RAM)
- Active Directory Domain Services (AD DS) + DNS
- Group Policy Management Console (GPMC)
- PowerShell (ActiveDirectory, ADDSDeployment, GroupPolicy modules)

## Setup / how to reproduce

**Prerequisites:** An Azure free account (or VirtualBox with 8GB+ host RAM), basic familiarity with Windows Server and PowerShell.

**1. Provision the VM**
Windows Server 2025 Datacenter, `Standard_B2s`, RDP port 3389 open, on Azure.

**2. Install AD DS and GPMC**
```powershell
Install-WindowsFeature -Name AD-Domain-Services,GPMC -IncludeManagementTools
```

**3. Promote to a new forest root domain controller**
```powershell
Import-Module ADDSDeployment
Install-ADDSForest -DomainName 'lab.local' -DomainNetBiosName 'LAB' -InstallDns:$true
```

**4. Create the OU structure**
```powershell
"IT","Finance","HR","Sales","Computers" | ForEach-Object {
    New-ADOrganizationalUnit -Name $_ -Path "DC=lab,DC=local"
}
```

**5. Create security groups and users, then assign membership**
Full scripts in [`/scripts`](./scripts) — see `New-ADGroup`, `New-ADUser`, `Add-ADGroupMember`.

**6. Create and link the GPO to the IT OU**
Via Group Policy Management: password policy, 15-minute lockout, removable-storage denial.

**7. Join a second VM to the domain**
```powershell
Add-Computer -DomainName "lab.local" -Credential (Get-Credential) -Restart
```

**8. Move the new computer object into the correct OU**
This step is easy to miss — see *Key challenge* below.
```powershell
Move-ADObject -Identity "CN=<COMPUTERNAME>,CN=Computers,DC=lab,DC=local" -TargetPath "OU=IT,DC=lab,DC=local"
```

**9. Verify**
```powershell
gpupdate /force
gpresult /r
```
Confirm the GPO appears under "Applied Group Policy Objects" and that policy enforcement (e.g. screen lock timing) actually takes effect.

## Key challenge + solution

Joining the client VM to the domain succeeded, but the GPO didn't apply — `gpresult /r` showed no linked policies. The cause wasn't the GPO or the domain join at all: Windows drops every new computer account into a default `Computers` container that sits outside the OU hierarchy, regardless of which OU you intended it for. The fix was a single `Move-ADObject` call relocating the computer into the IT OU, after which `gpupdate /force` applied the policy immediately. It's a reminder that GPO troubleshooting starts with confirming *where* an object lives before questioning the policy itself.

## What I'd improve next time

For a real enterprise deployment, I'd automate this entirely — PowerShell scripts for OU, group, and user provisioning, and version-controlled GPO baselines — rather than the manual, click-through process used here. Manual configuration doesn't scale past a handful of accounts and leaves no audit trail, both of which matter the moment this moves from a lab to production.

