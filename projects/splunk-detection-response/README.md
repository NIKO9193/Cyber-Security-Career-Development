# Detection and response: catching the attack in Splunk

**Status:** complete · Dec 31, 2026

This project closes the loop on my [Nessus vulnerability assessment](../nessus-vulnerability-assessment/README.md). There, I *found* the holes in a Metasploitable host; here, I prove I can *detect* someone using them. I forwarded Metasploitable's logs into my existing Splunk server, ran a telnet brute-force attack from Kali against a service the scan had flagged, then built a detection search, a scheduled alert, and a monitoring dashboard that catches it. It's the attacker-and-defender half of a SOC analyst's job, built on top of the scan.

**Skills shown:** syslog forwarding from a legacy host, Splunk data inputs and indexing, SPL detection logic (`rex`, `stats`, `timechart`), alerting, and dashboard building — plus adapting when tools don't cooperate.

## Progress

- [x] Forward Metasploitable's logs to Splunk over syslog
- [x] Confirm events arriving in a dedicated `metasploitable` index
- [x] Run a brute-force attack from Kali against a flagged service
- [x] Write a detection search that isolates the attack
- [x] Save it as a scheduled alert with a threshold
- [x] Build a "Telnet Brute Force Monitor" dashboard
- [x] Write it up

## Lab setup

Everything runs in VirtualBox on the private host-only network.

| VM | Address | Role |
| --- | --- | --- |
| Ubuntu-Splunk | 192.168.56.101 | Splunk Enterprise server (from my [Splunk project](../splunk-log-analysis/README.md)) |
| Metasploitable | 192.168.56.107 | Intentionally vulnerable target (the attacked box) |
| Kali Linux | 192.168.56.103 | Attacker |

## Build log

### 1. Getting logs off an ancient box

Metasploitable runs Ubuntu 8.04, so the Splunk Universal Forwarder I used on Windows won't install. The old box runs the classic `syslogd`, which can only forward on port 514, so I pointed its syslog straight at the Splunk server. On Metasploitable:

```bash
printf '*.*\t@192.168.56.101\n' | sudo tee -a /etc/syslog.conf
sudo /etc/init.d/sysklogd restart
```

Splunk runs as a non-root `splunk` user, which can't bind a privileged port like 514. So on the Splunk box I redirected incoming syslog to a high port that Splunk *can* listen on:

```bash
sudo iptables -t nat -A PREROUTING -p udp --dport 514 -j REDIRECT --to-port 1514
```

Then in Splunk I created a `metasploitable` index and a UDP data input on port 1514 (sourcetype `syslog`). A quick `logger "hello from metasploitable"` confirmed the whole chain worked end to end.

![Test log from Metasploitable arriving in the metasploitable index](screenshots/01-logs-in-splunk.png)

### 2. The attack

I started with an SSH brute force, but hit a wall — Metasploitable's SSH is so old that modern Kali won't negotiate a shared MAC algorithm:

![Hydra failing against SSH with a key-exchange error](screenshots/02-ssh-kex-error.png)

That's actually a better story, because it pushed me to **telnet** — one of the cleartext findings from my Nessus scan. I built a short password list (real password last) and ran Hydra against telnet instead:

```bash
echo -e "password\n123456\nletmein\nmsfadmin" > pass.txt
hydra -l msfadmin -P pass.txt telnet://192.168.56.107
```

![Hydra running the telnet brute force](screenshots/03-telnet-bruteforce.png)

Hydra's telnet detection is unreliable and reported no confirmed password, but that doesn't matter — the four login attempts still hit the box and generated the log events I needed.

### 3. Finding the attack in Splunk

The attempts showed up as a rapid burst of `in.telnetd` connections, all from the Kali IP (192.168.56.103), many within the same second:

![Raw telnet connection events from the Kali IP](screenshots/04-telnet-events.png)

That burst *is* the brute-force signature. I turned it into a detection by extracting the source IP and counting connections per source:

```
index=metasploitable process=in.telnetd "connect from"
| rex "connect from (?<src_ip>\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})"
| stats count by src_ip
| sort -count
```

One row, one source, six connections in seconds — exactly what a normal user never does.

![Detection search showing 6 connections from one source](screenshots/05-detection-search.png)

### 4. Alerting

I added a threshold (`| where count >= 5`) so a single legitimate login stays quiet but a burst fires, then saved it as a scheduled alert that runs hourly over the last 60 minutes and triggers on any result, with the hit logged to Splunk's Triggered Alerts.

![Saving the detection as a scheduled alert](screenshots/06-alert.png)

Note: on the free Splunk license, scheduled alerts don't actually fire, so this would run on a licensed deployment. The saved search and alert config are the deliverable.

### 5. The dashboard

Finally, a **Telnet Brute Force Monitor** with three panels: the top source IPs, a total-attempts tile, and attempts over time. The time chart makes the attack obvious — flat all day, then a single sharp spike at the minute the brute force ran.

![Telnet Brute Force Monitor dashboard with a spike at the attack time](screenshots/07-dashboard.png)

## What I learned

- **Old systems need old techniques.** No forwarder and no SSH — syslog over UDP 514 was the way in, and a port redirect kept Splunk running safely as non-root.
- **A failed approach can be the better story.** The SSH key-exchange error forced the pivot to telnet, which tied the detection straight back to a Nessus finding.
- **The signature is the shape, not the success.** Hydra never confirmed a password, but a burst of connections from one source in seconds is the brute force, plainly visible once the data is in Splunk.
- **Always check the search before saving a panel.** Splunk's "Save As" grabs whatever is in the search bar, which is easy to get wrong — editing the dashboard's source XML directly is the reliable fix.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Universal Forwarder won't install on Ubuntu 8.04 | Forwarded logs with the built-in `syslogd` over UDP 514 instead |
| Splunk (non-root) can't bind port 514 | `iptables` redirect from 514 to 1514, where Splunk listens |
| Hydra SSH failed with a key-exchange / MAC error | Pivoted to telnet, which also matched a Nessus cleartext finding |
| Dashboard panels kept saving with the wrong search | Edited the dashboard's Source (Simple XML) directly to set each panel |

---

All attacks in this project target only my own lab machines.
