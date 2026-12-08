# Project 01 — Windows Server Administration: Technical Lab Record

## 1. Project information

| Field | Details |
|---|---|
| Portfolio area | IT Infrastructure and Systems Projects |
| Project | Project 01 — Windows Server Administration and Operational Baseline |
| Practical date | 8 December 2026 |
| Workstation | Windows 10 Pro, 64-bit |
| Server | Azure VM — Windows Server 2022 Datacenter Azure Edition |
| Server access | Remote Desktop Protocol (RDP) |
| Shell | Windows PowerShell; elevated session on server |
| Activity type | Read-only inspection, except local lab directory creation |

## 2. Objective and scope

Establish a repeatable operational baseline across a local Windows workstation and a separate Azure Windows Server VM. The checks cover host identity, OS details, running services, processes, local users, local groups, Administrators membership, NTFS permissions on the workstation lab folder, and a bounded sample of recent System events.

This is an inspection exercise, not a hardening or remediation exercise.

## 3. Architecture and environment separation

Two independent environments were used:

1. **Workstation:** Windows 10 Pro. Used for PowerShell administration practice and inspection of a local lab directory.
2. **Azure server:** Windows Server 2022 Datacenter Azure Edition. Accessed through RDP, with an elevated PowerShell session confirmed by the console title.

No new Azure resources were deployed for this project. The hostname and local account identifiers are generalized in this public copy.

## 4. Workstation procedure and findings

### 4.1 Create a reusable lab workspace

Commands executed (the user-profile component is generalized in this public copy):

```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\IT-Labs" -Force
Set-Location "$env:USERPROFILE\IT-Labs"
```

**Observed:** The lab directory was created and the PowerShell working location changed to that directory.

### 4.2 Hostname and operating-system baseline

```powershell
hostname
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsArchitecture
```

**Observed:** Windows 10 Pro, version 2009, 64-bit. The workstation hostname is omitted from this public copy.

### 4.3 Running services

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"} | Measure-Object
```

**Observed:** 140 services were in the Running state in the captured run. This is a point-in-time count, not a service-health verdict.

### 4.4 Process inspection

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
```

**Observed:** The top entries included multiple Chrome processes, Explorer, and Microsoft.AAD.BrokerPlugin.

**Interpretation:** The PowerShell `CPU` property represents accumulated processor time, not instantaneous CPU percentage. Process IDs and CPU totals are transient.

### 4.5 Local identity, users and groups

```powershell
whoami
Get-LocalUser
Get-LocalGroup
whoami /groups
Get-LocalGroupMember -Group "Administrators"
```

**Observed:** The current interactive identity, local accounts, local groups, token group entries, and local Administrators membership were successfully enumerated. Personal account names are intentionally generalized or omitted in this public copy.

**Security interpretation:** Group membership is not, by itself, proof that a particular PowerShell process is elevated. User Account Control can affect the token used by a process.

### 4.6 NTFS permissions on the workstation lab folder

```powershell
Get-Acl "$env:USERPROFILE\IT-Labs" | Format-List Path, Owner, AccessToString
```

**Observed:** The folder owner was the current local user. The displayed access entries granted Full Control to SYSTEM, BUILTIN\Administrators, and the current user.

**Limitations:** No ACL changes or access-denial tests were performed. The displayed entries do not establish effective access for every possible identity.

### 4.7 Recent System events

```powershell
Get-WinEvent -LogName System -MaxEvents 10 |
Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

**Observed:** The latest 10 returned events in the captured workstation output were Information-level. Providers included Windows Update Client, Service Control Manager, and Windows Kernel-General.

**Interpretation:** This was a bounded sample only; it does not prove the entire System log is free of warnings or errors.

## 5. Azure Windows Server procedure and findings

### 5.1 Confirm server identity and OS edition

```powershell
hostname
(Get-CimInstance Win32_OperatingSystem).Caption
```

**Observed:** The RDP session was connected to a Windows Server 2022 Datacenter Azure Edition VM. The PowerShell window title showed an Administrator session.

### 5.2 Running services

```powershell
(Get-Service | Where-Object Status -eq Running).Count
```

**Observed:** 82 services were Running in the captured run. This is a point-in-time count, not a service-health verdict.

### 5.3 Top processes

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
```

**Observed top process names:** MsMpEng, System, dwm, WindowsAzureGuestAgent, and SearchApp.

**Interpretation:** MsMpEng is associated with Microsoft Defender Antivirus; WindowsAzureGuestAgent is an Azure VM guest agent process. The CPU values represent accumulated CPU time, not instantaneous utilization.

### 5.4 Local users and enabled state

```powershell
Get-LocalUser | Select-Object Name, Enabled
```

**Observed:** The server-local account list included enabled administrative and lab accounts, while built-in DefaultAccount, Guest, and WDAGUtilityAccount entries were disabled in the captured output. Account names are generalized in this public copy.

No account was created, enabled, disabled, or modified.

### 5.5 Local Administrators group

```powershell
Get-LocalGroupMember -Group Administrators
```

**Observed:** The query returned the server's configured administrative sign-in account as a local member of the Administrators group. Its exact name is omitted from this public copy.

This output does not establish that no other account can obtain administrative rights through other mechanisms or nested groups.

### 5.6 Recent System events

```powershell
Get-WinEvent -LogName System -MaxEvents 10 |
Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

**Observed:** The latest 10 returned events in the captured server sample were Information-level. Visible providers included Service Control Manager and Microsoft-Windows-TPM-WMI; Event IDs included 7036 and 1808.

This limited sample is not a complete audit of the System log.

## 6. Complete distinct command register

The following register consolidates every distinct inspection command used in the practical. Commands that contained personal user-profile paths are represented using `$env:USERPROFILE` in this public copy; this is the portable equivalent for the same user-profile workspace.

### 6.1 Workstation — workspace

```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\IT-Labs" -Force
Set-Location "$env:USERPROFILE\IT-Labs"
```

### 6.2 Workstation — identity, OS and services

```powershell
hostname
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsArchitecture
Get-Service | Where-Object {$_.Status -eq "Running"} | Measure-Object
```

### 6.3 Workstation — processes, accounts and groups

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
whoami
Get-LocalUser
Get-LocalGroup
whoami /groups
Get-LocalGroupMember -Group "Administrators"
```

### 6.4 Workstation — ACL and event log

```powershell
Get-Acl "$env:USERPROFILE\IT-Labs" | Format-List Path, Owner, AccessToString
Get-WinEvent -LogName System -MaxEvents 10 | Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

### 6.5 Azure Windows Server — identity and OS

```powershell
hostname
(Get-CimInstance Win32_OperatingSystem).Caption
```

### 6.6 Azure Windows Server — services, processes, users, groups and events

```powershell
(Get-Service | Where-Object Status -eq Running).Count
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
Get-LocalUser | Select-Object Name, Enabled
Get-LocalGroupMember -Group Administrators
Get-WinEvent -LogName System -MaxEvents 10 | Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

## 7. Troubleshooting note

An initial multi-section PowerShell reporting attempt produced a pipeline-binding error because a `Write-Host` heading received pipeline input. The incomplete command was cancelled with Ctrl+C. The inspection commands were then executed separately and the required outputs were obtained.

**Assessment:** This was a command-composition issue. It is not evidence of a Windows Server fault.

## 8. Operational findings and limitations

| Area | Verified | Not established |
|---|---|---|
| Host and OS | OS identity and edition in both environments | Complete hardware inventory |
| Services | Running-service counts at capture time | Whether every service is configured as intended |
| Processes | Top five by accumulated CPU time | Real-time CPU saturation or bottleneck |
| Accounts | Local accounts and enabled state | Whether every account is required or compliant |
| Groups | Local Administrators membership | Complete effective-rights analysis |
| NTFS | Owner and displayed access entries on workstation lab folder | Effective access for every identity; server-side ACL validation |
| Events | Latest 10 returned System events per environment | Full log health or absence of earlier warnings/errors |

## 9. Security, change control and cloud cost

- Inspection commands were read-only.
- The only local filesystem change was creation of the lab workspace directory.
- No services were started, stopped, restarted, or reconfigured.
- No processes were terminated.
- No users or group memberships were changed.
- No NTFS permissions were changed.
- No event logs were cleared.
- No new Azure resources were deployed; the existing VM was reused.
- After cloud labs, review VM, disk, public IP, and other billable resource state. Deallocate compute when it is not needed, while accounting for resources that may continue to incur charges.
- Screenshots must be reviewed and redacted before publication. Never commit passwords, tokens, private keys, public IP addresses, subscription IDs, or personal account identifiers.

## 10. Validation and handover

- [x] Workstation hostname and OS inspected
- [x] Workstation running services counted
- [x] Workstation top processes inspected
- [x] Workstation local users and groups enumerated
- [x] Workstation Administrators membership inspected
- [x] Workstation lab-folder ACL inspected
- [x] Workstation recent System events inspected
- [x] Azure Windows Server edition verified over RDP
- [x] Azure running services and top processes inspected
- [x] Azure local users and Administrators membership inspected
- [x] Azure recent System events inspected
- [x] Findings and command register documented
- [ ] Screenshot evidence uploaded and reviewed

**Conclusion:** The practical established a read-only administration baseline across a Windows 10 workstation and an Azure Windows Server 2022 VM. Results are separated by environment and limited to the outputs actually observed. The practical is complete; screenshot evidence and final portfolio sign-off remain pending.
