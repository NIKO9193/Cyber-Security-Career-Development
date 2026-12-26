# Log analysis with Splunk

**Status:** in progress · started Dec 25, 2026

The goal is to collect logs from a Windows VM in Splunk, run a password-guessing attack against that VM from Kali, and then find the attack in the logs.

## Progress

- [x] Build the Ubuntu Server VM
- [x] Install Splunk Enterprise and open its web interface
- [x] Set Splunk to receive logs on port 9997 and start at boot
- [ ] Finish the Windows 11 target VM (installing)
- [ ] Send Windows Security and Sysmon logs to Splunk
- [ ] Attack the Windows VM from Kali with nmap and Hydra
- [ ] Find the failed logins (event 4625), then build an alert and dashboard
- [ ] Write up the findings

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

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Typo in the server's hostname | Renamed it with `hostnamectl` |
| Could not paste into the VM window | Connected over SSH from Windows Terminal |
| `http://ubuntu-splunk:8000` would not load (`DNS_PROBE_FINISHED_NXDOMAIN`) | My PC had no DNS record for that name, so I used the VM's IP address |

---

All attacks in this project target only my own lab machines.
