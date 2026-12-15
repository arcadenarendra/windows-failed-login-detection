# Lab setup and evidence collection

[Case overview](../README.md) · [Investigation report](../report/findings.md)

## Environment

| VirtualBox guest | Address | Role |
| --- | --- | --- |
| Ubuntu · `soc-ubuntu` | `192.168.56.101/24` | SSH client |
| Windows 10 · `SOC-WIN` | `192.168.56.102/24` | OpenSSH server on TCP 22 |

The original lab notes record four replies in each direction with zero packet loss. This checked reachability before authentication testing. The [evidence index](../screenshots/README.md) includes the setup, connectivity tests, SSH session and server logs.

## Setup checks

On Ubuntu I checked the interface and Windows reachability.

```bash
ip -4 addr
ping -c 4 192.168.56.102
```

On Windows I checked the adapter, the Ubuntu connection, the dedicated standard account and the audit policy.

```cmd
ipconfig
ping 192.168.56.101
net user soclab
auditpol /get /subcategory:"Logon"
```

I used the following elevated Windows command to enable success and failure auditing in the lab.

```cmd
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

## Event Viewer review

1. In **Windows Logs → Security**, filter the last hour for `4625`. Record the filter total separately from the number of verified account matches.
2. Open each event and check the failed account, computer, logon type, status, substatus, process and network fields.
3. Filter for `4624` and inspect **New Logon**. Compare the account and timestamp with **Applications and Services Logs → OpenSSH → Operational**.
4. Read the OpenSSH message before classifying the result. Capture each relevant event's record ID and the system time zone when available.

The existing captures lack record IDs and time zone information. See the [evidence gaps](../report/findings.md#evidence-gaps) for the remaining checks.
