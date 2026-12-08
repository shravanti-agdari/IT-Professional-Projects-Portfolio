# Project 01 — Windows Server Administration and Operational Baseline

<sub>IT Infrastructure & Systems Projects · Project 01 · Practical lab completed 8 December 2026</sub>

## Executive summary

A structured, read-only administration assessment was performed across a Windows 10 workstation and an Azure-hosted Windows Server 2022 Datacenter Azure Edition virtual machine. The lab demonstrates repeatable PowerShell-based inspection of operating-system identity, services, processes, local accounts, local group membership, NTFS access controls, and recent System events.

**Outcome:** Core inspection tasks completed in both environments. Detailed procedures and the complete command register are provided in the technical report. Screenshot evidence is pending upload and review.

## Project objectives

- Establish a baseline for two distinct Windows environments.
- Inspect running services and process activity.
- Review local accounts, groups, and Administrators membership.
- Inspect the owner and access entries on a designated workstation lab directory.
- Review a bounded sample of recent System events.
- Record findings without confusing observations with fault diagnoses.
- Maintain a reproducible PowerShell command register and evidence trail.

## Environment overview

| Environment | Platform | Access | Scope |
|---|---|---|---|
| Workstation | Windows 10 Pro, 64-bit | Local PowerShell | Workstation administration and lab-folder ACL inspection |
| Server | Windows Server 2022 Datacenter Azure Edition | RDP, elevated PowerShell | Server-side administration baseline |

The environments were inspected independently. Workstation results are not presented as Azure server results.

## Verified highlights

| Check | Workstation | Azure Windows Server |
|---|---:|---:|
| Running services at capture time | 140 | 82 |
| Process inspection | Top five by accumulated CPU time | Top five by accumulated CPU time |
| Local accounts | Enumerated | Enumerated |
| Administrators membership | Inspected | Inspected |
| Recent System events | Latest 10 returned | Latest 10 returned |

Additional workstation-only ACL inspection recorded the lab directory owner and displayed access entries. The recent event samples contained Information-level events; this limited sample does not establish that the complete logs contain no warnings or errors.

## Technical documentation

- [Detailed implementation record and complete PowerShell command register](Day-06-Lab-Documentation.md)
- [Evidence index and screenshot requirements](Evidence/README.md)

## Security, change control and limitations

- The assessment was primarily read-only. No services were restarted, no processes were terminated, no users or groups were changed, no ACLs were modified, and no event logs were cleared.
- The only local filesystem change was creation of the lab workspace directory.
- Service counts and process CPU totals are point-in-time observations; accumulated CPU time is not instantaneous utilization.
- Event review was limited to the latest 10 returned System events in each environment.
- No new Azure resources were deployed. Existing resources were reused.
- Personal account names and environment-specific identifiers are generalized in this public portfolio copy. Screenshots must be reviewed and redacted before publication.

## Project status

- [x] Workstation administration checks
- [x] Azure Windows Server checks over RDP
- [x] Technical findings and command register documented
- [ ] Screenshot evidence uploaded and reviewed
- [ ] Final evidence audit and portfolio sign-off

**Status:** Practical completed; evidence review pending.

## Source learning record

The structured day-by-day learning record is maintained separately in the [IT-Infrastructure-Operations repository](https://github.com/shravanti-agdari/IT-Infrastructure-Operations/tree/main/01-Windows-Server-Administration/Day-06-Project-01-Windows-Server-Administration-Lab). This portfolio entry presents the same project as a standalone professional case study.
