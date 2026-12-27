# 03 · Why did Ethan’s name change in the middle of the timeline?

DC01 · December 24, 2026 · MST

I created Ethan Carter in the Finance OU, added him to the Finance group, removed him and disabled the account. I knew there should be four changes. Only two rows in the [CSV](../evidence/Case-03-AD-Account-Lifecycle-Timeline.csv) contain the text `ethan.carter`.

| Time | Event | Literal value of `user.target.name` | Action by Administrator |
|---|---|---|---|
| 14:14:24 | 4720 | `ethan.carter` | Created the account |
| 14:18:45 | 4728 | `Ethan Carter` | Added to `GG_Finance_Users` |
| 14:21:36 | 4729 | `Ethan Carter` | Removed from `GG_Finance_Users` |
| 14:24:07 | 4725 | `ethan.carter` | Disabled the account |

## How I connected the four rows

I searched DC01 by event code first. The [new user dialog](../screenshots/29-AD-Ethan-Carter-Account-Setup.webp) showed the display name and sign-in name together. That gave me a way to connect the two spellings in this controlled test. In a larger directory I’d check the account SID in the source records before combining events for people with similar names.

I used two separate checks at the end. Ethan was absent from the [Finance group list](../screenshots/33-AD-Finance-Group-After-Removal.png), and the [Finance OU](../screenshots/35-AD-Ethan-Carter-Account-Disabled.webp) still showed his disabled account. The group list alone couldn’t tell me whether he could still sign in.

## Reproduce the search

In Wazuh Discover, select `wazuh-events-v5*` and use December 24, 14:13–14:26 (2026, dashboard time). Sort by time ascending.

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
