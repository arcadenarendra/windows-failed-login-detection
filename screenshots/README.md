# Evidence index

[Case overview](../README.md) · [Investigation report](../report/findings.md)

All 11 captures appear below in collection order. The evidence IDs preserve the original report references. Each focused view links to the same evidence as its full capture.

| ID | Focused view | Original | Observation |
| --- | --- | --- | --- |
| E06 | [Ubuntu IP configuration and ping](views/01-ubuntu-connectivity.svg) | [PNG](01-ubuntu-connectivity.png) | The Ubuntu interface shows `192.168.56.101/24`. All four requests to `192.168.56.102` received replies. |
| E07 | [Windows IP configuration and ping](views/02-windows-connectivity.svg) | [PNG](02-windows-connectivity.png) | Windows shows `192.168.56.102` with mask `255.255.255.0`. All four requests to Ubuntu returned with zero packet loss. |
| E08 | [Local test account](views/03-test-account.svg) | [PNG](03-test-account.png) | The account was active and belonged to the local Users group. |
| E09 | [Logon audit policy](views/04-audit-policy.svg) | [PNG](04-audit-policy.png) | Windows recorded the Logon audit policy as **Success and Failure**. |
| E10 | [SSH client session](views/05-ssh-authentication.svg) | [PNG](05-ssh-authentication.png) | The terminal shows rejected attempts followed by a Windows prompt for `soclab@SOC-WIN`. The prompts alone cannot identify the target of each Security event. |
| E11 | [Failed logon filter](views/06-security-log.svg) | [PNG](06-security-log.png) | The last-hour filter returned 11 records for event 4625. The three newest rows span five seconds. |
| E01 | [Incorrect password and network fields](views/07-network-details.svg) | [PNG](07-network-details.png) | The 22:23:04 record shows the caller, incorrect-password substatus and empty source fields. |
| E04 | [Earlier incorrect password](views/08-earlier-failure.svg) | [PNG](08-earlier-failure.png) | At 22:22:59 Windows recorded a second verified instance of the same incorrect-password substatus for `soclab`. |
| E05 | [Different target account](views/09-other-target.svg) | [PNG](09-other-target.png) | The 22:16:39 failure targeted `NOUSER`, so I excluded it from the count for `soclab`. |
| E02 | [Successful Windows logon](views/10-successful-login.svg) | [PNG](10-successful-login.png) | The New Logon section identifies the local account at 22:23:27. |
| E03 | [OpenSSH client address](views/11-openssh-operational-log.svg) | [PNG](11-openssh-operational-log.png) | The acceptance message identifies the Ubuntu client and its source port. |

The General pane describes only the selected event. The 22:23:02 row in E11 has no corresponding detail capture.
