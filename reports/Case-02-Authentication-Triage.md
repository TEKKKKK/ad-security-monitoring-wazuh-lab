# 02 · Did the account with four failures ever sign in?

CLIENT01 · December 23, 2026 · Discover display time

I recognized `tekadmin` because I had entered it several times during the exercise. I wanted to check whether the successful records at the end of the timeline belonged to that name.

| Time | Event | Count | Name and field |
|---|---|---:|---|
| 17:39:12–17:39:42 | 4625 | 4 | `tekadmin` in `user.target.name` |
| 17:40:22 | 4625 | 1 | `labadmin` in `user.target.name` |
| 17:40:23 | 4624 | 2 | `LabAdmin` in `user.target.name` |
| 17:40:23 | 4672 | 1 | `LabAdmin` in `user.name` |

## Why I opened the raw events

The [CSV](../evidence/Case-02-Authentication-Event-Timeline.csv) shows the account names and outcomes. I went back to the Windows records for the failure details.

- **Record 24962.** I matched the [PowerShell result](../screenshots/21-Windows-Failed-Logon-History-4625.webp) to the [XML in Discover](../screenshots/23-Wazuh-Unknown-Username-4625.webp). The target was `CLIENT01\\tekadmin`. The XML showed substatus `0xc0000064`, logon type 2, `consent.exe` and the loopback address `::1`.
- **Record 24975.** The [labadmin failure](../screenshots/25-Wazuh-Invalid-Logon-Type-4625.webp) showed status `0xc000010b` and logon type 11. I kept it separate from the earlier tekadmin failures.

I also checked the two failures displayed at 17:39:42. The export has different fractional timestamps for those rows. I counted them as separate records without assuming each row represented a separate password entry.

**My assessment:** likely benign activity in this lab. I knew I had tried the wrong username, and none of the eight rows showed a successful sign-in for tekadmin. I wouldn’t have that first-hand context when reviewing another person’s workstation.

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and use December 23, 17:38–17:42 (2026, dashboard time). Sort by time ascending.

```text
wazuh.agent.name:"CLIENT01" AND (event.code:"4624" OR event.code:"4625" OR event.code:"4672") AND (user.target.name:"tekadmin" OR user.target.name:"labadmin" OR user.target.name:"LabAdmin" OR user.name:"LabAdmin" OR user.name:"labadmin")
```

## Evidence links

- [21 Windows Failed Logon History 4625](../screenshots/21-Windows-Failed-Logon-History-4625.webp)
- [22 Wazuh Repeated Logon Failures 4625](../screenshots/22-Wazuh-Repeated-Logon-Failures-4625.webp)
- [23 Wazuh Unknown Username 4625](../screenshots/23-Wazuh-Unknown-Username-4625.webp)
- [24 Wazuh CLIENT01 Authentication Timeline](../screenshots/24-Wazuh-CLIENT01-Authentication-Timeline.webp)
- [25 Wazuh Invalid Logon Type 4625](../screenshots/25-Wazuh-Invalid-Logon-Type-4625.webp)
