<div align="center">

# 🗺️ Roadmap

**From self-taught beginner to first SOC / security analyst role**

![Goal](https://img.shields.io/badge/First_application-Feb_2027-blue)
![Security+](https://img.shields.io/badge/Security%2B-Apr_2027-orange)
![Status](https://img.shields.io/badge/Phase_1-in_progress-yellow)

[← Back to README](README.md)

_Last updated: Dec 28, 2026_

</div>

---

> [!NOTE]
> The home lab write-up and the first project sit in Phase 1 on purpose, so something visible is live before the first applications go out. I update this file weekly.

> [!TIP]
> **Up next:** write up the home lab, finish Course 3 of the Google certificate, and finish TryHackMe Pre-Security.

## 📅 Timeline

```mermaid
gantt
    title Path to the first SOC analyst role
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Phases
    Phase 1 Foundations and first proof :active, p1, 2026-12-01, 2027-02-28
    Phase 2 Certification and projects  :p2, 2027-02-01, 2027-04-30
    section Milestones
    First application                   :milestone, m1, 2027-02-01, 0d
    Security+ passed                    :milestone, m2, 2027-04-30, 0d
```

| Phase | Focus                           | Window                      |
| :---: | ------------------------------- | --------------------------- |
| [1](#-phase-1-foundations-and-first-proof) | Foundations and first proof     | Dec 2026 – Feb 2027         |
| [2](#-phase-2-certification-and-more-projects) | Certification and more projects | Feb – Apr 2027              |
| [3](#-phase-3-network-and-job-search) | Network and job search          | Start now, ramp up Feb 2027 |
| [4](#-phase-4-level-up) | Level up                        | After landing a role        |

_Click a section below to expand or collapse its checklist._

---

## 🧱 Phase 1: Foundations and first proof

**Dec 2026 – Feb 2027**

<details open>
<summary><b>🎓 Google Cybersecurity Certificate</b> (2 of 8 complete)</summary>

<br>

- [x] **Course 1:** Foundations of Cybersecurity
- [x] **Course 2:** Play It Safe: Manage Security Risks
- [ ] **Course 3:** Connect and Protect: Networks and Network Security
- [ ] **Course 4:** Tools of the Trade: Linux and SQL
- [ ] **Course 5:** Assets, Threats, and Vulnerabilities
- [ ] **Course 6:** Sound the Alarm: Detection and Response
- [ ] **Course 7:** Automate Cybersecurity Tasks with Python
- [ ] **Course 8:** Put It to Work: Prepare for Cybersecurity Jobs

</details>

<details open>
<summary><b>🧪 Hands-on and skills</b></summary>

<br>

- [x] Start TryHackMe (Pre-Security)
- [ ] Finish TryHackMe Pre-Security, then start the **SOC Level 1** path
- [ ] Networking basics: `TCP/IP`, `DNS`, `DHCP`, `HTTP/S`, common ports, the OSI model
- [ ] Read packet captures in **Wireshark** (follow a TCP stream, filter DNS and HTTP)

</details>

<details open>
<summary><b>📁 Portfolio (pulled forward)</b></summary>

<br>

- [ ] Build the home lab: `VirtualBox`, `Kali`, `Windows 11 VM`, `Ubuntu Server` on an isolated network
  - [x] Kali VM
  - [x] Ubuntu Server VM, running Splunk Enterprise
  - [x] Windows 11 target VM
- [x] **Log analysis with Splunk** (done, moved up from Phase 2): forwarded Windows event logs to Splunk, detected a failed-login brute force from Kali, and built an alert and dashboard. See the [build log](projects/splunk-log-analysis/README.md)
  - [x] Install Splunk, set it to receive logs and start at boot
  - [x] Forward Windows Security and Sysmon logs
  - [x] Run the nmap + Hydra attack and find it in Splunk (event 4625)
  - [x] Build the alert and dashboard
  - [x] Publish the findings
- [x] **Infrastructure monitoring with Zabbix:** built a Zabbix server, connected the Splunk and Windows VMs, and tested an alert with a planned outage. See the [build log](projects/zabbix-monitoring/README.md)
- [x] **Vulnerability assessment with Nessus** (done, moved up from Phase 2): scanned a vulnerable host with Nessus Essentials, triaged 69 findings by severity and exploitability, and wrote a prioritized remediation report. See the [build log](projects/nessus-vulnerability-assessment/README.md)
- [x] **Detection and response in Splunk** (done): forwarded Metasploitable's logs to Splunk, ran a telnet brute force from Kali against a scanned service, and built a detection search, scheduled alert, and monitoring dashboard. Closes the loop from the Nessus scan to detection. See the [build log](projects/splunk-detection-response/README.md)
- [ ] Home lab write-up: network diagram, what's running, how it's isolated
- [ ] Packet analysis write-up: capture traffic in Wireshark and document one attack (port scan or ARP spoofing) and how it appears on the wire
- [ ] Publish the first TryHackMe write-up

</details>

<details open>
<summary><b>💼 Job-search groundwork</b></summary>

<br>

- [x] Set up a security-focused LinkedIn
- [ ] Update this repo weekly with what I finished and learned

</details>

---

## 🛡️ Phase 2: Certification and more projects

**Feb – Apr 2027**

<details>
<summary><b>📜 Certification</b></summary>

<br>

- [ ] Study for **CompTIA Security+ (SY0-701)** with Professor Messer's free course plus practice exams
- [ ] Score **85%+** on three different practice exams before booking
- [ ] **Pass Security+**
- [ ] Splunk Core Certified User

</details>

<details>
<summary><b>🔬 Projects</b> (each gets its own repo or folder and a write-up with screenshots)</summary>

<br>

- [ ] **Log analysis, part 2:** add Linux auth logs to the Splunk lab from Phase 1
- [x] **Vulnerability scan** (done, moved up to Phase 1): scanned a vulnerable host with Nessus Essentials and wrote a report ranking findings by severity with fixes. See the [build log](projects/nessus-vulnerability-assessment/README.md)
- [ ] **Python script:** parse a log file and flag suspicious patterns (a game or mod log works as a first dataset)
- [ ] **Network segmentation:** separate the lab from the main network with a managed switch and an `OPNsense` firewall
- [ ] **Intrusion detection:** run it on the firewall's lab network, tune the alerts, then switch to blocking

</details>

<details>
<summary><b>🎯 Hands-on practice</b></summary>

<br>

- [ ] Complete **10** TryHackMe rooms and write up at least **3**
- [ ] Do **10** LetsDefend or Blue Team Labs Online alert investigations
- [ ] Learn **MITRE ATT&CK** basics and tag my write-ups with technique IDs

</details>

---

## 🤝 Phase 3: Network and job search

**Start now, ramp up Feb 2027**

<details>
<summary><b>📝 Application toolkit</b></summary>

<br>

- [ ] Resume built around projects, tools, and certs, with links to the repos
- [ ] Spreadsheet of applications, contacts, and follow-ups
- [ ] Prepare **5 interview stories:** a troubleshooting problem, a project, a mistake and what I learned, learning something fast, working with others

</details>

<details>
<summary><b>🔁 Weekly and monthly rhythm</b></summary>

<br>

| Cadence | Action                                                                                                                  |
| :-----: | ----------------------------------------------------------------------------------------------------------------------- |
| Weekly  | Connect with **5** SOC analysts or recruiters on LinkedIn with a short, specific message                                |
| Weekly  | Apply to **5** roles: SOC Analyst (Tier 1), Security Analyst, IT help desk, junior GRC, IT support with a security focus |
| Monthly | Attend **1** local event (OWASP NYC, BSides NYC, NYC security meetups) and talk to **2** people                          |

</details>

<details>
<summary><b>🧠 Technical interview practice</b></summary>

<br>

- [ ] CIA triad
- [ ] Incident response steps
- [ ] Common attacks: phishing, brute force, SQL injection, DDoS
- [ ] TCP vs UDP
- [ ] What happens when you visit a website

</details>

---

## 🚀 Phase 4: Level up

**After landing a role**

<details>
<summary><b>Next certifications and skills</b></summary>

<br>

- [ ] **CompTIA CySA+** (SOC and analyst track)
- [ ] **Microsoft SC-900**, then SC-200 if the employer uses Defender or Sentinel
- [ ] **Blue Team Level 1 (BTL1)** for hands-on SOC skills
- [ ] One cloud platform's security basics (AWS or Azure)
- [ ] Long-term: **CISSP** (about 5 years of experience required)
- [ ] Optional: **OSCP** if I move toward offensive security
- [ ] **AI security basics:** the OWASP Top 10 for LLMs (how AI apps get attacked, like prompt injection) and MITRE ATLAS (ATT&CK for AI systems)

</details>
