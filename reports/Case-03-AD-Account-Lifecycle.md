# Case 03 — Could I trace Ethan Carter from account creation to disablement?

DC01 · December 24, 2026 · MST · Active Directory lab

Wazuh captured four successful changes by Administrator. I checked the group changes against the membership list in Active Directory Users and Computers.

| Time | Event | Change |
|---|---|---|
| 14:14:24 | 4720 | Created `ethan.carter` in the Finance OU |
| 14:18:45 | 4728 | Added Ethan Carter to `GG_Finance_Users` |
| 14:21:36 | 4729 | Removed Ethan Carter from the group |
| 14:24:07 | 4725 | Disabled `ethan.carter` |

**Investigation note.** The account events used the sign-in name, while the group events displayed the full name. I searched by host and event code first, then checked both forms of the name against the Finance account. A filter limited to `ethan.carter` would have missed the membership changes.

**Outcome.** The lab account remained in the Finance OU with a disabled account icon. The final Finance group list excluded Ethan. This verifies removal from the tested group and account disablement. Other access paths and existing sessions were outside the exercise.

**Evidence.** DC01 Discover timeline and Finance OU and group screenshots. Associated export — [Case-03-AD-Account-Lifecycle-Timeline.csv](../evidence/Case-03-AD-Account-Lifecycle-Timeline.csv).

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and set the absolute time range to the displayed date and times above. Use DQL and sort by time ascending.

```text
wazuh.agent.name:"DC01" AND (event.code:"4720" OR event.code:"4728" OR event.code:"4729" OR event.code:"4725")
```

## Evidence links

- [29 AD Ethan Carter Account Setup](../screenshots/29-AD-Ethan-Carter-Account-Setup.webp)
- [30 Wazuh Ethan Carter Account Created 4720](../screenshots/30-Wazuh-Ethan-Carter-Account-Created-4720.webp)
- [31 AD Ethan Carter Added to Finance](../screenshots/31-AD-Ethan-Carter-Added-to-Finance.webp)
- [32 Wazuh Ethan Carter Added to Finance 4728](../screenshots/32-Wazuh-Ethan-Carter-Added-to-Finance-4728.webp)
- [33 AD Finance Group After Removal](../screenshots/33-AD-Finance-Group-After-Removal.png)
- [34 Wazuh Ethan Carter Removed from Finance 4729](../screenshots/34-Wazuh-Ethan-Carter-Removed-from-Finance-4729.webp)
- [35 AD Ethan Carter Account Disabled](../screenshots/35-AD-Ethan-Carter-Account-Disabled.webp)
- [36 Wazuh Ethan Carter Account Disabled 4725](../screenshots/36-Wazuh-Ethan-Carter-Account-Disabled-4725.webp)
- [37 Wazuh Ethan Carter Account Lifecycle](../screenshots/37-Wazuh-Ethan-Carter-Account-Lifecycle.webp)
