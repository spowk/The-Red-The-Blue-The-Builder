# The Red, The Blue, The Builder

A cybersecurity lab seen from three sides. I built it, attacked it, and then followed my own attack in the Wazuh SIEM (Security Information and Event Management).

> **Privacy note:** IP addresses, hostnames, domain names, usernames and passwords have been left out on purpose. All testing was done for learning.

## The Builder (infrastructure)

| Role | Hardware | System |
|---|---|---|
| Wazuh SIEM manager | Intel NUC | Ubuntu |
| Attacker machine | Intel NUC | Parrot OS |
| Victim endpoint | Dell Optiplex 3070 | Windows 11 with the Wazuh agent |

## The Red (offensive operations)

1. **Reconnaissance:** network enumeration with Nmap. The first scan reported the host as down, because it did not answer ping. Scanning again with `-Pn` (skip the ping check) showed RDP (Remote Desktop Protocol) open.
2. **Initial access:** RDP brute-force, then remote access with `xfreerdp`.
3. **Persistence and privilege escalation:** adding a rogue local administrator account.

## The Blue (defensive operations)

Wazuh recorded 66 alerts mapped to MITRE ATT&CK during the attack.

| Time | What Wazuh saw | Alerts | Rule |
|---|---|---|---|
| 12:12 | First wave of failed logons | 20 | 60122, level 5 |
| 12:21 | Second wave of failed logons | 16 | 60122, level 5 |
| 12:21 | **Multiple Windows logon failures**, the brute-force alert (T1110) | 1 | 60204, level 10 |
| 12:22 | Third wave of failed logons | 19 | 60122, level 5 |
| 12:29 | One more failed logon | 1 | 60122, level 5 |
| 14:15, 14:26, 14:36 | Three successful remote logons over RDP (T1021.001, T1078.002, T1550.002) | 9 | 92653 and 92657, levels 3 and 6 |

![Wazuh MITRE ATT&CK dashboard showing the wave of failed logons around 12:20 and the remote logons after 14:15](dashboard.png)

I also ran a Security Configuration Assessment (SCA) on the endpoint, to check its settings against a CIS benchmark.

## What to look for as a defender

- Many failed logons within a few seconds are the clearest sign. Here the level 10 alert came during the second wave.
- The successful logons came later and had a low level, 3 and 6. On their own they are easy to miss. Next to the failed logons before them, they tell the whole story.
- A new local administrator account soon after a remote logon needs to be checked straight away.

## Tools

Wazuh, Nmap, xfreerdp, Parrot OS, Ubuntu, Windows 11, MITRE ATT&CK
