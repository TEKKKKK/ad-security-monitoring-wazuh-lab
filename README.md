# Active Directory security monitoring with Wazuh

A Finance employee appeared in the HR access group. I used Windows Security events on DC01 to identify the administrator account that made the change, measure how long the membership lasted, and verify its removal in Active Directory.

This was a controlled exercise with fictional accounts. I ran four investigations using manual searches in Wazuh Discover. Each report includes the query, the evidence I used and the limits of the finding.

## Featured investigation · HR group membership

![DC01 recorded Administrator adding Emma Wilson to GG_HR_Users at 21:40:39 and removing her at 21:43:30](screenshots/42-Wazuh-Emma-Wilson-HR-Membership-Timeline.webp)

On December 24, 2026, DC01 recorded **2 minutes 51 seconds** between the group addition and removal. I compared Emma’s [original memberships](screenshots/38-AD-Emma-Wilson-Baseline-Membership.webp) with the [HR group list](screenshots/39-AD-Emma-Wilson-Added-to-HR.png) and [final memberships](screenshots/41-AD-Emma-Wilson-Membership-After-Removal.webp). Finance membership remained in place. Whether Emma opened any HR files remains unknown.

[Read the investigation](reports/Case-04-HR-Group-Remediation.md) · [Inspect the two events](evidence/Case-04-Unauthorized-Group-Membership-Timeline.csv)

## Investigations

| Report | Finding | Evidence |
|---|---|---|
| [01 · Privileged logon](reports/Case-01-Privileged-Logon.md) | Two linked logons appeared within one second. The 4672 record identified the session that received special privileges. | [4 events](screenshots/20-Wazuh-LabAdmin-Authentication-Timeline.webp) |
| [02 · Authentication failures](reports/Case-02-Authentication-Triage.md) | Four failures targeted tekadmin and one targeted labadmin. Only LabAdmin had successful logons in the results. | [8 rows](evidence/Case-02-Authentication-Event-Timeline.csv) |
| [03 · Account lifecycle](reports/Case-03-AD-Account-Lifecycle.md) | Ethan Carter appeared under his sign-in name and display name across account creation, group changes and disablement. | [4 rows](evidence/Case-03-AD-Account-Lifecycle-Timeline.csv) |
| [04 · Cross-department access](reports/Case-04-HR-Group-Remediation.md) | The same administrator account added and removed the simulated unauthorized membership. | [2 rows](evidence/Case-04-Unauthorized-Group-Membership-Timeline.csv) |

## Lab topology

VirtualBox NAT Network · `IAM-Lab` · `192.168.50.0/24` · `corp.tek-lab.test`

```mermaid
flowchart LR
    C["CLIENT01 · Windows 11<br/>192.168.50.20"] -->|AD and DNS| D["DC01 · Windows Server 2025<br/>192.168.50.10"]
    C -->|Windows events| W["WAZUH01 · Ubuntu 24.04<br/>192.168.50.30"]
    D -->|Windows events| W
    W -->|Indexed events| V["Wazuh Discover"]
```

WAZUH01 hosted the Wazuh 5.0 manager, indexer and dashboard. CLIENT01 and DC01 each ran an agent. The diagram shows their roles across the exercises. The VMs were sometimes powered down between tests.

## How I checked collection and timing

1. **Verify the event at both ends.** I checked [Application event 777 in PowerShell](screenshots/10-Windows-Test-Event-777.webp) and matched its host and message to the [raw event in Discover](screenshots/13-Wazuh-Test-Event-Details-777.webp).
2. **Check agent freshness.** CLIENT01 still showed a green indicator with an [older keepalive](screenshots/27-Wazuh-CLIENT01-Last-Keepalive.webp). The [agent list](screenshots/28-Wazuh-DC01-Active-CLIENT01-Disconnected.webp) later showed CLIENT01 disconnected and DC01 active. I verified DC01 collection with a [new account event](screenshots/30-Wazuh-Ethan-Carter-Account-Created-4720.webp).
3. **Separate clock readings.** During the early workstation tests, the raw Windows timestamp and the dashboard time differed even after accounting for the time zone. I checked UTC and adjusted the lab clocks. I retained the displayed times in the reports and used session IDs to correlate logons. The CSV exports contain display times without a time-zone field.

The CSV files contain selected columns in newest-first order. The reports reconstruct events in chronological order. The [screenshot collection](screenshots/) includes setup and raw event details absent from the CSV exports.

## Related labs

- [Identity and access management](https://github.com/TEKKKKK/active-directory-iam-lab) documents how group membership controls departmental shares.
- [Access review and remediation](https://github.com/TEKKKKK/ad-access-review-remediation-lab) tests effective share access from CLIENT01. Here I investigated the directory changes recorded by DC01.
