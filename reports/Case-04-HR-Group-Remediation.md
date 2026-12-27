# Case 04 — How long was a Finance user in the HR group?

DC01 · December 24, 2026 · MST · Active Directory lab

Emma Wilson appeared in `GG_HR_Users` for approximately **2 minutes 51 seconds**. The lab scenario treated this cross-department change as unapproved. I found the records through a manual Discover search.

| Evidence | Observation |
|---|---|
| 38 | Emma’s baseline included Domain Users and the Finance group. |
| 39 | The HR member list showed Emma’s account under the Finance OU. |
| 40 | At 21:40:39, event 4728 recorded Administrator adding Emma to the HR group. |
| 41 | After removal, Emma’s direct memberships matched the baseline. |
| 42 | At 21:43:30, event 4729 recorded Administrator removing Emma from the same group. |

**Decision.** I removed the HR membership and retained Finance membership. The before-and-after account views and the two successful DC01 events support closing the simulated membership issue.

**Impact.** The interval measures group membership. No file-access records were reviewed, so whether Emma opened HR files remains unknown. In a live investigation I would check the approval record and review file-server audit logs for the account before drawing a conclusion about data exposure.

**Evidence.** Screenshots 38–42. Associated export — [Case-04-Unauthorized-Group-Membership-Timeline.csv](../evidence/Case-04-Unauthorized-Group-Membership-Timeline.csv).

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and set the absolute time range to the displayed date and times above. Use DQL and sort by time ascending.

```text
wazuh.agent.name:"DC01" AND (event.code:"4728" OR event.code:"4729") AND group.name:"GG_HR_Users" AND user.target.name:"Emma Wilson"
```

## Evidence links

- [38 AD Emma Wilson Baseline Membership](../screenshots/38-AD-Emma-Wilson-Baseline-Membership.webp)
- [39 AD Emma Wilson Added to HR](../screenshots/39-AD-Emma-Wilson-Added-to-HR.png)
- [40 Wazuh Emma Wilson Added to HR 4728](../screenshots/40-Wazuh-Emma-Wilson-Added-to-HR-4728.webp)
- [41 AD Emma Wilson Membership After Removal](../screenshots/41-AD-Emma-Wilson-Membership-After-Removal.webp)
- [42 Wazuh Emma Wilson HR Membership Timeline](../screenshots/42-Wazuh-Emma-Wilson-HR-Membership-Timeline.webp)
