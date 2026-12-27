# Investigating Windows sign-ins and Active Directory changes with Wazuh

I entered `tekadmin` a few times on my Windows test machine. Later, the Wazuh timeline showed five failed logons, two successes and a special privileges event, all within about 71 seconds. How many of those failures actually involved the account that signed in?

![CLIENT01 results showing four failures for tekadmin, one for labadmin and three successful events for LabAdmin](screenshots/24-Wazuh-CLIENT01-Authentication-Timeline.webp)

**One.** I read the results from the bottom up. The first four failures were for `tekadmin`. The fifth was for `labadmin`, followed by two successful logon records for `LabAdmin`. Then the target column went blank.

That last row was the one I would have missed by filtering only on `user.target.name`. In the privilege event, LabAdmin appeared under `user.name`. I kept both fields in the search and checked the underlying Windows records before drawing a conclusion.

[Read the sign-in investigation](reports/Case-02-Authentication-Triage.md) · [Check the eight CSV rows](evidence/Case-02-Authentication-Event-Timeline.csv)

## Four questions I used the logs to answer

I ran these exercises in a VirtualBox lab with fictional accounts. I searched Windows events manually in Wazuh Discover. Each report includes the DQL query and the records I used.

| Investigation | What helped me answer it |
|---|---|
| [01 · Which session received special privileges?](reports/Case-01-Privileged-Logon.md) | Both logons showed the same second. I matched the logon ID in event 4672 to the linked sessions in 4624. |
| [02 · Which account failed and which succeeded?](reports/Case-02-Authentication-Triage.md) | The target names split the failures into two groups. The raw XML showed different failure details. |
| [03 · Where did Ethan’s group changes go?](reports/Case-03-AD-Account-Lifecycle.md) | Searching for `ethan.carter` alone would miss the two rows that used `Ethan Carter`. |
| [04 · How long was Emma in the HR group?](reports/Case-04-HR-Group-Remediation.md) | I paired the addition and removal on DC01, then checked her memberships in Active Directory. |

## What changed between my access review and this lab

In my [access review](https://github.com/TEKKKKK/ad-access-review-remediation-lab), I signed in as Emma and tried to open the HR share. Here I repeated the group change and looked at what a reviewer could reconstruct after I had already removed her.

![DC01 timeline showing the addition and removal of Emma Wilson from GG_HR_Users](screenshots/42-Wazuh-Emma-Wilson-HR-Membership-Timeline.webp)

Emma’s final membership list looked just like her starting list. The [two DC01 events](evidence/Case-04-Unauthorized-Group-Membership-Timeline.csv) preserved the **2 minutes 51 seconds** in between. They identified the account that made the changes. I’d need separate file activity records to say whether Emma opened anything during that interval.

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

[How I set up the department groups and file permissions](https://github.com/TEKKKKK/active-directory-iam-lab)
