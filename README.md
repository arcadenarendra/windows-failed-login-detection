![Windows Failed Login Detection & Analysis • Narendra Prajapati • 11 host-wide failures, two verified for soclab and one correlated success](diagrams/case-overview.svg)

# Windows Failed Login Detection & Analysis

I traced a successful SSH login to the Ubuntu VM **23 seconds after the last confirmed password failure** on Windows. The Security log showed three failures within five seconds. I could verify the target account for only two of them.

> [!NOTE]
> **Analyst assessment**  
> The events fit the controlled lab test. The evidence does not establish compromise. The three-failure threshold remains unconfirmed.

[Investigation report](report/findings.md) · [Evidence index](screenshots/README.md) · [Collection notes](scripts/collection.md)

## Lab environment

![Ubuntu client soc-ubuntu at 192.168.56.101 connects over SSH on TCP 22 to Windows 10 SOC-WIN at 192.168.56.102. Windows Security and OpenSSH record the activity.](diagrams/topology.svg)

I used a dedicated local account, `SOC-WIN\soclab`, on a private VirtualBox network. I reviewed the Windows Security and OpenSSH Operational logs in Event Viewer.

## Network configuration and connectivity

I tested both directions before reviewing authentication. The replies confirmed that each VM could reach the other. The SSH session and server logs provide the evidence for authentication.

Select any screenshot to open the complete original.

**E06 · Ubuntu IP configuration and ping**

The Ubuntu interface shows `192.168.56.101/24`. All four requests to `192.168.56.102` received replies.

[![Ubuntu IP configuration and ping](screenshots/views/01-ubuntu-connectivity.svg)](screenshots/01-ubuntu-connectivity.png)

**E07 · Windows IP configuration and ping**

Windows shows `192.168.56.102` with mask `255.255.255.0`. All four requests to Ubuntu returned with zero packet loss.

[![Windows IP configuration and ping](screenshots/views/02-windows-connectivity.svg)](screenshots/02-windows-connectivity.png)

## Windows configuration and SSH test

<details>
<summary><strong>View the local account and audit policy</strong></summary>

**E08 · Local test account**

The account was active and belonged to the local Users group.

[![Local test account](screenshots/views/03-test-account.svg)](screenshots/03-test-account.png)

**E09 · Logon audit policy**

Windows recorded the Logon audit policy as **Success and Failure**.

[![Logon audit policy](screenshots/views/04-audit-policy.svg)](screenshots/04-audit-policy.png)

</details>

**E10 · SSH client session**

The terminal shows rejected attempts followed by a Windows prompt for `soclab@SOC-WIN`. The prompts alone cannot identify the target of each Security event.

[![SSH client session](screenshots/views/05-ssh-authentication.svg)](screenshots/05-ssh-authentication.png)

## What the logs supported

![Two confirmed failures at 22:22:59 and 22:23:04 surround an unverified target at 22:23:02. A successful login follows at 22:23:27.](diagrams/sequence.svg)

| Time | Event | Finding |
| --- | --- | --- |
| 22:16:39 | [4625](screenshots/09-other-target.png) | I excluded `NOUSER` because it was a different account. |
| 22:22:59 | [4625](screenshots/08-earlier-failure.png) | Windows rejected an incorrect password for `soclab`. |
| 22:23:02 | [4625](screenshots/06-security-log.png) | The row is visible in the list. Its target account is unknown. |
| 22:23:04 | [4625](screenshots/07-network-details.png) | A second incorrect password for `soclab`. The source fields are blank. |
| 22:23:27 | [4624](screenshots/10-successful-login.png) + [OpenSSH 4](screenshots/11-openssh-operational-log.png) | Both logs support one successful login from `192.168.56.101`. |

All times are from the Windows display on 14 December 2026. The captures omit the time zone and unique event record IDs.

> [!IMPORTANT]
> **Manual detection rule**  
> Count three or more distinct failures for the same account on the same host within five minutes. The last-hour filter returned 11 failures across the host. Only two records in the cluster qualify on the available evidence. I reviewed the records manually and did not generate an automated alert.

## Key evidence

**E11 · Failed logon filter**

The last-hour filter returned 11 records for event 4625. The three newest rows span five seconds.

[![Failed logon filter](screenshots/views/06-security-log.svg)](screenshots/06-security-log.png)



### E01 · Incorrect password

At 22:23:04, the target was `soclab` and the caller was `sshd.exe`. Substatus `0xC000006A` identifies an incorrect password. Windows recorded a dash for both the source address and port.

[![Incorrect password and network fields](screenshots/views/07-network-details.svg)](screenshots/07-network-details.png)

<details>
<summary><strong>Compare the earlier failure and the excluded account</strong></summary>

**E04 · Earlier incorrect password**

At 22:22:59 Windows recorded a second verified instance of the same incorrect-password substatus for `soclab`.

[![Earlier incorrect password](screenshots/views/08-earlier-failure.svg)](screenshots/08-earlier-failure.png)

**E05 · Different target account**

The 22:16:39 failure targeted `NOUSER`, so I excluded it from the count for `soclab`.

[![Different target account](screenshots/views/09-other-target.svg)](screenshots/09-other-target.png)

</details>

### E02 · Successful Windows logon

At 22:23:27, **New Logon** identifies `SOC-WIN\soclab`. I used that account and timestamp to find the corresponding SSH entry.

[![Successful Windows logon](screenshots/views/10-successful-login.svg)](screenshots/10-successful-login.png)

### E03 · Client address from OpenSSH

The matching message reads `Accepted password for soclab from 192.168.56.101 port 49580 ssh2`. This identifies the Ubuntu client for the successful connection only.

[![OpenSSH client address](screenshots/views/11-openssh-operational-log.svg)](screenshots/11-openssh-operational-log.png)

## What remains open

The next check is the target account and record ID of the 22:23:02 event. To attribute the failures to a client, I would also need the corresponding OpenSSH failure messages. The later success alone cannot establish who initiated the earlier attempts.

[Review all 11 evidence files](screenshots/README.md) · [Read the field analysis](report/findings.md#field-analysis)

## References

- Microsoft Learn — [4625, failed logon](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) and [4624, successful logon](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- Microsoft Learn — [OpenSSH logging on Windows](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/enable-openssh-verbose-logging)
"# windows-failed-login-detection" 
