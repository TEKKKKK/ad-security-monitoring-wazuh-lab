# 01 · Which LabAdmin session received special privileges?

CLIENT01 · December 22, 2026 · 19:31:20 in Discover

I had four rows with the same displayed second: one failed logon (4625), two successful logons (4624) and one assignment of special privileges (4672). Sorting by time put them in order, but I still had two candidate sessions.

## Following the IDs through the XML

| Record | Field I checked | Value |
|---|---|---|
| 4624 · [Logon details](../screenshots/16-Wazuh-Successful-Logon-Details-4624.webp) | `TargetLogonId` | `0x3acee6` |
| 4624 · [Same session](../screenshots/18-Wazuh-UAC-Token-Details-4624.webp) | `TargetLinkedLogonId` | `0x3ace40` |
| 4624 · [Companion record](../screenshots/17-Wazuh-Linked-Logon-Sessions-4624.webp) | `TargetLinkedLogonId` | `0x3acee6` |
| 4672 · [Record 24299](../screenshots/19-Wazuh-Special-Privileges-Assigned-4672.webp) | `SubjectLogonId` | `0x3ace40` |

The link points in both directions. The first screenshot’s session ID appears as the linked ID in the companion record. The privilege event names **0x3ace40** as its own subject logon ID.

I could now explain why two success rows appeared during the elevation exercise without assuming I typed credentials twice. The privilege list tells me what Windows assigned to that session. I didn’t check whether a process used any of those privileges.

I kept this comparison on CLIENT01 and used the dashboard time to locate the records. The raw Windows time differed from the dashboard during this test.

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and use December 22, 19:30–19:33 (2026, dashboard time). Sort by time ascending.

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
