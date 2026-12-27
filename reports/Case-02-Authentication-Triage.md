# Case 02 — Did the failed logons lead to a successful sign-in under the same name?

CLIENT01 · December 23, 2026 · Wazuh display time · Active Directory lab

The eight records split across two usernames. The lab operator confirmed entering `tekadmin` several times on CLIENT01.

| Time | Event | Count | Account |
|---|---|---:|---|
| 17:39:12–17:39:42 | 4625 | 4 | tekadmin |
| 17:40:22 | 4625 | 1 | labadmin |
| 17:40:23 | 4624 | 2 | LabAdmin |
| 17:40:23 | 4672 | 1 | LabAdmin |

I checked the raw XML for record 24962. It showed `tekadmin`, target domain `CLIENT01`, substatus `0xc0000064`, process `consent.exe` and address `::1`. The later failure for `labadmin` had a different status, `0xc000010b`. I kept those failure reasons separate.

**Disposition.** Likely benign lab activity. No successful tekadmin logon appeared in this result set. Grouping all five failures under LabAdmin would have overstated the evidence for repeated attempts against that account.

**Evidence.** CLIENT01 Security records, Wazuh results and operator confirmation. Associated export — [Case-02-Authentication-Event-Timeline.csv](../evidence/Case-02-Authentication-Event-Timeline.csv).

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and set the absolute time range to the displayed date and times above. Use DQL and sort by time ascending.

```text
wazuh.agent.name:"CLIENT01" AND (event.code:"4624" OR event.code:"4625" OR event.code:"4672") AND (user.target.name:"tekadmin" OR user.target.name:"labadmin" OR user.target.name:"LabAdmin" OR user.name:"LabAdmin" OR user.name:"labadmin")
```

## Evidence links

- [21 Windows Failed Logon History 4625](../screenshots/21-Windows-Failed-Logon-History-4625.webp)
- [22 Wazuh Repeated Logon Failures 4625](../screenshots/22-Wazuh-Repeated-Logon-Failures-4625.webp)
- [23 Wazuh Unknown Username 4625](../screenshots/23-Wazuh-Unknown-Username-4625.webp)
- [24 Wazuh CLIENT01 Authentication Timeline](../screenshots/24-Wazuh-CLIENT01-Authentication-Timeline.webp)
- [25 Wazuh Invalid Logon Type 4625](../screenshots/25-Wazuh-Invalid-Logon-Type-4625.webp)
