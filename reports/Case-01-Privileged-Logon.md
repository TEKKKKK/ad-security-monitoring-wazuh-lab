# Case 01 — Which LabAdmin session received special privileges?

CLIENT01 · December 22, 2026 · Wazuh display time · Active Directory lab

Four records appeared at 19:31:20. The session identifier tied the privilege assignment to one of the two successful logon records.

| Event | Records | Evidence |
|---|---:|---|
| 4625 | 1 | The failed logon targeted LabAdmin. |
| 4624 | 2 | LabAdmin appeared as the target of both successful logons. |
| 4672 | 1 | LabAdmin appeared as the subject. The raw event showed logon ID `0x3ace40`. |

I compared the new logon ID in 4624 with the subject logon ID in 4672. The elevated session matched `0x3ace40`. The other logon ID was `0x3acee6`. Searching only the target field would have missed the privilege record.

**Finding.** The records fit the local administrator elevation exercise. They show which session received privileges. They do not establish that the user exercised any particular privilege. The two success records alone cannot tell us how many times someone entered credentials.

**Evidence.** CLIENT01 Discover results and the expanded 4672 XML, record 24299. The table uses dashboard time because the original event timestamp and dashboard time differed during this exercise.

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and set the absolute time range to the displayed date and times above. Use DQL and sort by time ascending.

```text
wazuh.agent.name:"CLIENT01" AND (event.code:"4624" OR event.code:"4625" OR event.code:"4672") AND (user.name:"LabAdmin" OR user.target.name:"LabAdmin")
```

## Evidence links

- [14 Wazuh Failed Logon 4625](../screenshots/14-Wazuh-Failed-Logon-4625.webp)
- [16 Wazuh Successful Logon Details 4624](../screenshots/16-Wazuh-Successful-Logon-Details-4624.webp)
- [17 Wazuh Linked Logon Sessions 4624](../screenshots/17-Wazuh-Linked-Logon-Sessions-4624.webp)
- [18 Wazuh UAC Token Details 4624](../screenshots/18-Wazuh-UAC-Token-Details-4624.webp)
- [19 Wazuh Special Privileges Assigned 4672](../screenshots/19-Wazuh-Special-Privileges-Assigned-4672.webp)
- [20 Wazuh LabAdmin Authentication Timeline](../screenshots/20-Wazuh-LabAdmin-Authentication-Timeline.webp)
