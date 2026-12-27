# Log analysis with Splunk

**Status:** complete · Dec 25-26, 2026

I built a small SOC lab, attacked a Windows machine over Remote Desktop, and then found that attack in the logs as an analyst would. Kali (192.168.56.103) ran a password-guessing attack against a test account on the Windows VM (192.168.56.102); in Splunk, the failed logins (event 4625) all traced back to the one Kali address, which is the signature of a brute-force attempt. I turned that into a scheduled alert and a dashboard.

**Skills shown:** virtualization and network isolation, Sysmon, log forwarding, SPL searching, and turning raw events into a detection.

## Progress

- [x] Build the Ubuntu Server VM
- [x] Install Splunk Enterprise and open its web interface
- [x] Set Splunk to receive logs on port 9997 and start at boot
- [x] Build the Windows 11 target VM
- [x] Send Windows Security and Sysmon logs to Splunk
- [x] Attack the Windows VM from Kali with nmap and Hydra
- [x] Find the failed logins (event 4625)
- [x] Confirm the successful login from Kali (event 4624)
- [x] Build an alert and dashboard
- [x] Write up the findings

## Lab setup

Everything runs in VirtualBox on my main PC.

| VM | Role | Memory | CPUs | Disk |
| --- | --- | --- | --- | --- |
| Ubuntu Server 26.04.1 LTS | Splunk server | 8 GB | 4 | 100 GB |
| Windows 11 Enterprise (evaluation) | Target | 8 GB | 4 | 80 GB |
| Kali Linux 2026.3 | Attacker | 8 GB | 4 | |

The Ubuntu and Windows VMs each have two network adapters: NAT for downloads, and host-only for lab traffic. Attacks will stay on the host-only network.

## Build log

### 1. Ubuntu Server VM

I created the VM with 8 GB of memory and 4 CPUs, then installed Ubuntu Server with OpenSSH so I could manage it from Windows.

![VirtualBox hardware settings for the Ubuntu VM](screenshots/01-virtualbox-hardware.png)

I connected over SSH using the VM's host-only address.

![SSH session from Windows to the Ubuntu VM](screenshots/02-ssh-from-windows.png)

### 2. System updates

I installed the 60 pending updates and restarted before adding Splunk.

![System updates finished](screenshots/03-system-updates.png)

### 3. Splunk Enterprise

I downloaded Splunk Enterprise 10.9.0.3 straight to the VM and installed the package.

![Splunk package downloaded with wget](screenshots/04-splunk-download.png)

![Splunk package installing](screenshots/05-splunk-install.png)

I started Splunk as its own `splunk` user instead of root, then set it to start at boot:

```bash
sudo dpkg -i splunk-10.9.0.3-ea9017c935fa-linux-amd64.deb
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
sudo /opt/splunk/bin/splunk enable boot-start -user splunk
```

In the web interface, I turned on receiving on port 9997 for the Windows logs.

### 4. Sysmon on the Windows VM

I installed Sysmon 15.31 with the [SwiftOnSecurity configuration](https://github.com/SwiftOnSecurity/sysmon-config). Sysmon records more detail than the default Windows logs, such as the full command line of each new process.

```powershell
C:\Tools\Sysmon\Sysmon64.exe -accepteula -i C:\Tools\Sysmon\config.xml
Get-Service Sysmon64
```

![Sysmon service running on the Windows VM](screenshots/06-sysmon-running.png)

### 5. Windows logs in Splunk

I installed the Splunk Universal Forwarder on the Windows VM and pointed it at the Ubuntu VM on port 9997. This `inputs.conf` chooses which logs it sends:

```ini
[WinEventLog://Security]
disabled = 0
index = main
renderXml = false

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = main
renderXml = false
```

The forwarder runs as Local System, which is simple for a lab. A production machine should use an account with fewer permissions.

To confirm the logs were arriving, I counted events by source. The first check found 19,673 Security events and 1,107 Sysmon events.

```
index=main | stats count by host, source
```

![Security and Sysmon events from the Windows VM in Splunk](screenshots/07-windows-logs-in-splunk.png)

### 6. The attack, from Kali

With all three VMs on the host-only network, Kali is 192.168.56.103 and the Windows target is 192.168.56.102. I created a test user `labuser` on Windows, turned on Remote Desktop, and attacked only that lab machine.

First, an nmap scan found Remote Desktop (port 3389) open:

```bash
nmap -Pn -sV 192.168.56.102
```

![nmap scan showing port 3389 open](screenshots/08-nmap-scan.png)

Then a password-guessing attack with Hydra, using a short word list with the real password last so the failures come first:

```bash
hydra -l labuser -P pass.txt rdp://192.168.56.102
```

Hydra found the password:

![Hydra reporting the cracked password](screenshots/09-hydra-crack.png)

### 7. Finding the attack in Splunk

Back as the analyst, I searched the Security log for failed logins (event 4625), grouped by source address and account:

```
index=* source="*WinEventLog:Security" EventCode=4625 | stats count by Source_Network_Address, Account_Name | sort -count
```

The failures all came from one address, 192.168.56.103 (Kali), against `labuser` — the signature of a brute-force attempt.

![Failed logins from the Kali IP in Splunk](screenshots/10-detection-4625.png)

Next I checked whether the attacker got in, by searching for successful logins (event 4624):

```
index=* source="*WinEventLog:Security" EventCode=4624 | stats count by Source_Network_Address, Account_Name, Logon_Type | sort -count
```

Most results are normal Windows system activity. The last row is the one that matters: one successful login to `labuser` from 192.168.56.103 (Kali), with logon type 3, which means it came over the network. Failed logins and then a success from the same address show that the password was guessed and the account was compromised.

![Successful labuser login from the Kali IP in Splunk](screenshots/12-success-4624.png)

The login happened at **8:05:10 AM Eastern on December 26, 2026**. Getting that time right took an extra step, because the same event showed two different times and neither was mine:

| Where | Time shown | Time zone |
| --- | --- | --- |
| Event text, written by the Windows VM | 5:05:10 AM | Pacific (UTC-8) |
| Splunk's Time column | 1:05:10 PM | UTC |
| My local time | 8:05:10 AM | Eastern (UTC-5) |

![The same login event showing two different times](screenshots/13-login-time.png)

### 8. Alert and dashboard

I saved the failed-login search as a scheduled alert that triggers when more than five failures appear in an hour, so Splunk flags this automatically next time.

I also built a dashboard, **RDP Brute Force Monitor**, with three panels: failed logins over time, top source addresses, and the most-targeted accounts. The targeted-account panel uses a `rex` to pull the second account name from each 4625 event, which is the account the attacker aimed at:

```
index=* source="*WinEventLog:Security" EventCode=4625 | rex "Account Name:\\s+(?<target>\\S+)\\s" max_match=0 | eval acct=mvindex(target,1) | stats count by acct | sort -count
```

![RDP Brute Force Monitor dashboard](screenshots/11-dashboard.png)

## What I learned

- A brute-force attempt is easy to spot once logs are centralized: many failures from one source against one account, often followed by a single success.
- Sysmon and the Windows Security log together give a full picture, process activity plus authentication.
- Event 4625 carries two account-name fields, so a naive search can report the wrong user. Reading the raw event mattered.
- Check time zones before building a timeline. The Windows VM was on Pacific time and Splunk displayed UTC, so a search for the attack in my local time would have covered the wrong hours.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Typo in the server's hostname | Renamed it with `hostnamectl` |
| Could not paste into the VM window | Connected over SSH from Windows Terminal |
| Windows VM froze on a black screen after installing | Powered it off and started it again |
| `http://ubuntu-splunk:8000` would not load (`DNS_PROBE_FINISHED_NXDOMAIN`) | My PC had no DNS record for that name, so I used the VM's IP address |
| The same event showed two different times | The Windows VM was on Pacific time and Splunk displayed UTC, so I converted both to Eastern |

---

All attacks in this project target only my own lab machines.
