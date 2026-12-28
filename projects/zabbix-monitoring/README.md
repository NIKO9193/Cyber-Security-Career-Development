# Infrastructure monitoring with Zabbix

**Status:** complete · Dec 27-28, 2026

I built a Zabbix server to monitor the virtual machines in my home lab, then caused an outage on purpose to test it. Zabbix noticed the problem, raised an alert, emailed me, and recorded the recovery after I fixed it.

**Skills shown:** Linux server setup, monitoring agents on Linux and Windows, alert testing, and troubleshooting.

## Lab setup

Everything runs in VirtualBox on my main PC. The VMs talk to each other on a private host-only network.

| VM | Address | Role | Monitored with |
| --- | --- | --- | --- |
| Zabbix (Ubuntu Server 26.04.1) | 192.168.56.104 | Zabbix 8.0.1 server, database and web page | Its own agent |
| Ubuntu-Splunk (Ubuntu Server 26.04.1) | 192.168.56.101 | Splunk server from my [log analysis project](../splunk-log-analysis/README.md) | Zabbix agent 2 |
| Windows-Target (Windows 11 Enterprise evaluation) | 192.168.56.102 | Practice machine | Zabbix agent 2 |

```mermaid
flowchart LR
    Z[Zabbix server<br/>192.168.56.104] -->|checks port 10050| S[Ubuntu-Splunk<br/>192.168.56.101]
    Z -->|checks port 10050| W[Windows-Target<br/>192.168.56.102]
```

## Build log

### 1. Zabbix server

I created a new Ubuntu Server VM with 4 GB of memory, 2 CPUs and a 25 GB disk, so my finished Splunk server stayed untouched. I installed Zabbix 8.0 from its own package repository, with MariaDB for the database and Apache for the web page:

```bash
sudo apt install -y mariadb-server zabbix-server-mysql zabbix-frontend-php php-mysql zabbix-apache-conf zabbix-sql-scripts zabbix-agent2
```

![Zabbix packages installed on the new server](screenshots/01-zabbix-installed.png)

After creating the database and finishing the web setup, I changed the default admin password and took a snapshot.

### 2. Agent on the Splunk server

I installed Zabbix agent 2 and pointed it at the Zabbix server. These are the three settings that matter in `/etc/zabbix/zabbix_agent2.conf`:

```ini
Server=192.168.56.104
ServerActive=192.168.56.104
Hostname=Ubuntu-Splunk
```

![Agent running on the Splunk server with its settings](screenshots/02-splunk-agent.png)

### 3. Agent on Windows

I installed the Windows version from PowerShell, running as administrator:

```powershell
Start-Process msiexec -Wait -ArgumentList '/i C:\Tools\zabbix_agent2.msi /qn SERVER=192.168.56.104 SERVERACTIVE=192.168.56.104 HOSTNAME=Windows-Target'
Get-Service "Zabbix Agent 2"
```

Then I added both machines in Zabbix, using its built-in "Linux by Zabbix agent" and "Windows by Zabbix agent" templates. The templates come with ready-made checks and alerts.

## Testing it with an outage

To check that the monitoring worked, I stopped the agent on the Splunk server:

```bash
sudo systemctl stop zabbix-agent2
```

**Zabbix lost contact.** Ubuntu-Splunk turned red, while the other two machines stayed green, so it was clear the problem was on one machine and not the network.

![Ubuntu-Splunk unavailable while the other hosts are fine](screenshots/03-host-down.png)

**The alert fired at 12:01:31 AM.** It waits until the agent has been unavailable for 3 minutes, so one missed check doesn't raise a false alarm.

![Alert: Zabbix agent is not available](screenshots/04-alert.png)

**I started the agent again,** and Zabbix recorded the recovery at 12:05:31 AM. The problem had been open for 4 minutes.

```bash
sudo systemctl start zabbix-agent2
```

![The same problem with its recovery time](screenshots/05-recovered.png)

## Email alerts

An alert only helps if someone sees it, so I set Zabbix up to email me:

1. Created a Google app password just for Zabbix, so my real password isn't stored on the server.
2. Added it to Zabbix's Gmail media type and sent a test message.
3. Added my email address to the admin user and turned on the "Report problems to Zabbix administrators" action.

Then I ran the outage test again. The problem started at 12:40:31 AM, and the email arrived within the same minute.

![Email: Zabbix agent is not available on Ubuntu-Splunk](screenshots/06-problem-email.png)

After I started the agent again, a second email confirmed the recovery at 12:43:31 AM, 3 minutes after the alert.

![Email: problem resolved in 3 minutes](screenshots/07-resolved-email.png)

This has one gap: Zabbix can only send email while its own server is running. If that VM goes down, nothing alerts me.

## What I learned

- Monitoring isn't finished until it's tested. Causing a small outage showed me the whole cycle: detect, alert, fix, confirm.
- A short delay before an alert is a trade-off. It cuts false alarms, but it also means finding out a few minutes later.
- This alert means Zabbix can't reach the agent. It doesn't prove the whole server is down, so the first step is to check whether the machine itself still responds.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The new VM froze while starting the Ubuntu installer | Powered it off and started it again |
| Couldn't connect to the Splunk VM, and its console showed "soft lockup" errors | Restarted it with 2 CPUs instead of 4, then SSH worked again |
| The Windows agent didn't install, and a silent install shows no error | PowerShell wasn't running as administrator, so I ran it again with admin rights |
| The new server's clock was on UTC | Set it to Eastern with `timedatectl`, after a time zone mismatch in my Splunk project |

---

All monitoring and testing in this project is on my own lab machines.
