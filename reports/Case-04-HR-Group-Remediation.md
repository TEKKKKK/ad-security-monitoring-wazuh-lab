# 04 · How long was a Finance employee in the HR group?

DC01 · December 24, 2026 · MST

I added Emma Wilson to `GG_HR_Users` to simulate a change outside her approved Finance role. I then removed that membership and checked what evidence remained.

| Before | During | After |
|---|---|---|
| [Emma’s memberships](../screenshots/38-AD-Emma-Wilson-Baseline-Membership.webp) | [HR member list](../screenshots/39-AD-Emma-Wilson-Added-to-HR.png) | [Emma’s memberships](../screenshots/41-AD-Emma-Wilson-Membership-After-Removal.webp) |
| Domain Users and Finance | Emma appears in HR with a Finance OU path | Domain Users and Finance |

## The change that disappeared from the final view

I searched for the same host, group and member across both event codes. The [two rows](../evidence/Case-04-Unauthorized-Group-Membership-Timeline.csv) show `Administrator` in `user.name` and `Emma Wilson` in `user.target.name`.

| Time in Discover | Event | Action |
|---|---|---|
| 21:40:39.959 | 4728 | Added Emma to HR |
| 21:43:30.990 | 4729 | Removed Emma from HR |

The difference was about **2 minutes 51 seconds**. Looking only at the final AD screen, I would have missed the entire change.

I treated the membership as unauthorized because the exercise specified Finance-only access. The event records establish who made the change at the account level. They don’t contain an approval decision. For a real review I’d check the change request and file-server audit records before making a claim about HR data access.

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and use December 24, 21:39–21:45 (2026, dashboard time). Sort by time ascending.

```text
wazuh.agent.name:"DC01" AND (event.code:"4728" OR event.code:"4729") AND group.name:"GG_HR_Users" AND user.target.name:"Emma Wilson"
```

## Evidence links

- [38 AD Emma Wilson Baseline Membership](../screenshots/38-AD-Emma-Wilson-Baseline-Membership.webp)
- [39 AD Emma Wilson Added to HR](../screenshots/39-AD-Emma-Wilson-Added-to-HR.png)
- [40 Wazuh Emma Wilson Added to HR 4728](../screenshots/40-Wazuh-Emma-Wilson-Added-to-HR-4728.webp)
- [41 AD Emma Wilson Membership After Removal](../screenshots/41-AD-Emma-Wilson-Membership-After-Removal.webp)
- [42 Wazuh Emma Wilson HR Membership Timeline](../screenshots/42-Wazuh-Emma-Wilson-HR-Membership-Timeline.webp)
