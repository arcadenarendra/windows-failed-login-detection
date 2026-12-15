# Authentication investigation

[Case overview](../README.md) · [Evidence index](../screenshots/README.md) · [Collection notes](../scripts/collection.md)

**SOC-LAB-001** · 14 December 2026 · Controlled VirtualBox test

## Investigation question

Did one account on `SOC-WIN` accumulate three failed logons within five minutes, and could I identify the client behind the subsequent success?

**Decision.** Two failures qualify. A third event needs review. I could identify the client for the successful SSH session.

## Test context

The [Ubuntu](../screenshots/01-ubuntu-connectivity.png) and [Windows](../screenshots/02-windows-connectivity.png) checks show bidirectional connectivity. I verified the [local account](../screenshots/03-test-account.png) and [audit policy](../screenshots/04-audit-policy.png) before reviewing the [SSH session](../screenshots/05-ssh-authentication.png). I used the [Security filter](../screenshots/06-security-log.png) to identify the candidate events.

## Evidence timeline

| Windows time | Channel | Observation | Evidence |
| --- | --- | --- | --- |
| 22:16:39 | Security 4625 | The target was `NOUSER`. It falls outside the cluster and belongs to another account. | [E05](../screenshots/09-other-target.png) |
| 22:22:59 | Security 4625 | `soclab` failed with substatus `0xC000006A`. | [E04](../screenshots/08-earlier-failure.png) |
| 22:23:02 | Security 4625 | The list shows a failure. Its individual details are unavailable. | [E11](../screenshots/06-security-log.png) |
| 22:23:04 | Security 4625 | `soclab` failed again. The Windows event contains no source address or port. | [E01](../screenshots/07-network-details.png) |
| 22:23:27 | Security 4624 | Windows recorded a successful type 8 logon for `SOC-WIN\soclab`. | [E02](../screenshots/10-successful-login.png) |
| 22:23:27 | OpenSSH Operational 4 | The server accepted a password for `soclab` from `192.168.56.101` on client port `49580`. | [E03](../screenshots/11-openssh-operational-log.png) |

## Field analysis

I used **Account For Which Logon Failed** to group failures. The **Subject** section identifies the security context that requested authentication. Using the subject account would group events under the wrong identity.

| Field in the 22:23:04 event | Value | Interpretation |
| --- | --- | --- |
| Account and domain | `soclab` / `SOC-WIN` | Local account on the Windows VM |
| Logon type | `8` · NetworkCleartext | Describes how Windows received credentials at the authentication package. It does not imply the SSH traffic carried an unencrypted password. |
| Status | `0xC000006D` | General logon failure |
| Substatus | `0xC000006A` | Narrows the reason to an incorrect password |
| Caller | `C:\Windows\System32\OpenSSH\sshd.exe` | Associates the request with the Windows OpenSSH server |
| Source address and port | `-` / `-` | This record cannot identify the remote client. |

## Rule evaluation

I filtered Security for event 4625 over the last hour. The 11 rows included other accounts. For the lab rule I grouped distinct failures by computer and target account within a rolling five-minute window.

- **Counted** — 22:22:59 and 22:23:04 have different timestamps and the same target account.
- **Pending** — 22:23:02 falls between them. Its position in the list cannot establish the account.
- **Excluded** — 22:16:39 names a different target. The capture does not show its precise substatus.

The two verified failures are five seconds apart. A third distinct failure for the same account would satisfy this lab rule. The current evidence cannot confirm that condition. The threshold was chosen for this exercise and has not been tested against a production baseline.

## Correlation and disposition

Windows logged a success 23 seconds after the last confirmed failure. OpenSSH recorded the same account on the same server at the same displayed second. I treated these records as two observations of one login. Port `49580` belongs to the client. The server listens on TCP `22`.

The client address matches the Ubuntu VM used in the exercise. The available evidence supports authorized test activity. In a live investigation I would verify that the account owner expected the session and review subsequent activity before closing the case.

## Evidence gaps

1. Inspect the 22:23:02 record and collect the target domain, account and record ID. Compare IDs across all three failures.
2. Review the individual OpenSSH failure messages for matching timestamps, users and client addresses.
3. Record the Windows time zone and retain original event exports privately for independent verification. The displayed timestamps here have not been converted to UTC.
