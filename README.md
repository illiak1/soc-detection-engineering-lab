
# 🛡️ Enterprise SOC Detection & Threat Hunting Laboratory

> A production-modeled Security Operations Center (SOC) ecosystem built to engineering specifications. Designed to map the full lifecycle of enterprise attacks, forge custom detection logic, and orchestrate telemetry pipelines from ground zero.

---

## 🔎 The Engineering Mission

This laboratory isn't just a setup of security tools; it is a fully integrated, live deployment of a **Security Operations Center workflow**. The architecture maps the exact lifecycle of a real-world enterprise cyber attack:

$$\text{Attack Emulation} \longrightarrow \text{Multi-Layer Telemetry} \longrightarrow \text{SIEM Ingestion} \longrightarrow \text{Custom Detection Logic} \longrightarrow \text{Triage and Investigation}$$

By simulating a hybrid enterprise environment (Windows Server Active Directory and Linux nodes), this project establishes visibility across network, host, and domain boundaries, proving that defense is about **telemetry engineering**, not just log collection.

### ⚡ Technical Capabilities Demonstrated

####  🛠️ Technology Stack & Telemetry Sources

Instead of relying on a single log source, this infrastructure orchestrates a multi-layered defensive ecosystem:

* **SIEM & Analytics:** Wazuh Ecosystem (Manager, Indexer, Dashboard, and Agents) running custom detection rules.
* **Network Visibility:** Suricata NIDS integrated with Ubuntu UFW Firewall logs via `eve.json` telemetry.
* **Endpoint & Domain Security:** Microsoft Sysmon paired with native Windows Security Event Logs, capturing Active Directory authentication and detailed PowerShell process activity.
* **Adversary Emulation:** Kali Linux running controlled scripts utilizing Nmap, Hydra, and targeted Windows API/CMD probes.
* **Infrastructure Virtualization:** Hybrid environment hosting Windows Server 2022 (Domain Controller), Windows 11 Pro, and Ubuntu Server 22.04 inside VirtualBox.

#### 🧠 Custom Detection Engineering
* **Custom Detection Engineering:** Authored custom XML Wazuh rules from scratch to transition raw logs into high-fidelity, actionable alerts. The complete set of custom Wazuh detection rules, developed and tested in a laboratory environment, is available in the repository at [`/wazuh/local_rules.xml`](wazuh/local_rules.xml).
  
* **Telemetry Decoupling:** Bypassed reliance on generic signatures by fine-tuning detection rules for environment-specific telemetry markers (Process Access, PowerShell execution, and UFW firewall behavior).

#### 🧪 Threat Hunting & Adversary Emulation
* **Controlled Attack Generation:** Orchestrated tailored multi-stage attack scenarios (Nmap reconnaissance, Hydra brute-force, and suspicious privilege discovery commands).
* **Defensive Validation:** Validated the detection pipeline by performing threat hunting operations on generated alerts, tracing telemetry timestamps back to the precise adversary process ID.

---

## 🧑‍💻 SOC Analyst Workflow

The project follows a simplified Tier 1 SOC workflow from initial alert to escalation:

```text
Alert
  ↓
Validate
  ↓
Triage
  ↓
Correlate Telemetry
  ↓
Assess Severity
  ↓
Document Evidence
  ↓
Escalate to Tier 2
  ↓
Recommend Containment
```

---

## 🏗️ Laboratory Architecture

The environment consists of four virtual machines:

| Host | OS | IP | Role |
|---|---|---|---|
| **Kali** | Kali Linux 2024.x | `192.168.56.102` | Adversary Emulation |
| **Wazuh-SIEM** | Ubuntu Server 22.04 | `192.168.56.101` | SIEM + NIDS |
| **WinServer** | Windows Server 2022 | `192.168.56.103` | Active Directory Domain Controller |
| **WinUser1** | Windows 11 Pro | `192.168.56.104` | Domain-Joined Endpoint |

### Network

All systems communicate through an isolated:

```text
VirtualBox Host-Only Network — 192.168.56.0/24
```

![Lab Network Topology](screenshots/1-lab-network-virtualbox-topology.png)

---



## 📊 Detection Pipeline

The laboratory was designed around multiple telemetry layers rather than relying on a single log source.

```text
                   CONTROLLED ACTIVITY
                            │
             ┌──────────────┴──────────────┐
             │                             │
        Kali Linux                  Windows / Linux
             │                             │
      Nmap / Hydra                 Sysmon / Security
             │                     UFW / Authentication
             │                             │
             └──────────────┬──────────────┘
                            │
                        TELEMETRY
                            │
                   ┌────────▼────────┐
                   │      Wazuh      │
                   │     Manager     │
                   └────────┬────────┘
                            │
                   ┌────────▼────────┐
                   │ Detection Rules │
                   │ Correlation /   │
                   │     Alerts      │
                   └────────┬────────┘
                            │
                   ┌────────▼────────┐
                   │ Wazuh Dashboard │
                   │  Investigation  │
                   │ Threat Hunting  │
                   └─────────────────┘
```

---

## ⚙️ What I Built

### 1. SIEM Infrastructure

Deployed an all-in-one Wazuh Manager, Indexer and Dashboard environment on Ubuntu Server.

Configured:

* Centralized event collection
* Agent registration
* Security alerting
* Event indexing
* Dashboard visualization
* Custom detection rules

![Wazuh Dashboard](screenshots/2-wazuh-dashboard.png)

---

### 2. Network Detection

Deployed Suricata as a NIDS and integrated its `eve.json` telemetry into Wazuh.

Additionally configured UFW firewall logging and forwarded firewall events into the SIEM.

This created network visibility from two complementary sources:

```text
Firewall telemetry + NIDS telemetry
```

![Suricata Wazuh Network Alert](screenshots/3-suricata-wazuh-network-alert.png)

---

### 3. Active Directory Environment

Built a Windows enterprise-style identity environment using:

* Windows Server 2022
* Active Directory Domain Services
* DNS
* Domain users
* Windows 11 domain-joined workstation

Example domain:

```text
lab.local
```

The Windows 11 endpoint was joined to the domain and monitored using a Wazuh Agent.

![Domain Control](screenshots/4-domain-control.png)

![Active Directory Users](screenshots/5-active-directory-users.png)

---

### 4. Windows Endpoint Monitoring

Deployed Microsoft Sysmon on both Windows systems to provide detailed endpoint telemetry.

Monitored activity includes:

* Process creation
* Network connections
* Process access
* PowerShell activity
* Authentication events
* Security events
* Suspicious process behavior

Sysmon telemetry was forwarded to Wazuh through the Windows Event Channel.

![Wazuh Sysmon Event WinUser](screenshots/6-wazuh-sysmon-event-winuser.png)

Security Configuration Assessment in Wazuh on Windows 11.

![Security Configuration WinUser Wazuh](screenshots/7-security-configuration-winuser-wazuh.png)

---

## 🧪 Controlled Attack & Detection Validation

The lab was intentionally designed so that attacks are not the primary objective.

They are used as controlled activity generators to validate whether the SOC detects and investigates the resulting telemetry.

### Reconnaissance

Performed controlled network reconnaissance using Nmap in Kali Linux:

![Nmap Terminal](screenshots/8-nmap-terminal.png)

The generated network activity was observed through:

* Suricata
* UFW
* Wazuh

![Wazuh Alert](screenshots/9-wazuh-alert.png)

---

### Brute-Force Remote Access Testing — Ubuntu Server and Windows Server

Controlled authentication testing was performed against the Linux and Windows environments.

![Hydra Terminal Attack](screenshots/10-hydra-terminal-attack.png)

The resulting authentication failures generated security events that were collected and analyzed by Wazuh.

![Wazuh Alerts](screenshots/11-wazuh-alerts.png)

---

## 🧠 Detection Engineering

A major component of the project was creating custom Wazuh detection logic rather than relying exclusively on default rules.

Custom rules were designed to identify laboratory-specific security events and increase visibility into:

* Network reconnaissance
* Authentication failures
* Successful authentication following brute-force activity
* Suspicious Windows activity
* Sysmon process-access events
* PowerShell activity
* Active Directory security events

The objective was to move beyond simple log collection toward:

```text
Telemetry → Detection Logic → Alert → Investigation
```

Example of endpoint activity generated through PowerShell:

![Whoami Command Wazuh](screenshots/12-whoami-command-wazuh.png)

Detailed event information:

![Whoami Detailed Log](screenshots/13-whoami-detailed-log.png)

---

## 🔍 Threat Hunting & Investigation

After generating controlled security events, the Wazuh Dashboard was used to investigate the resulting alerts.

The investigation process focused on:

* Timestamp
* Agent
* Source IP
* Destination IP
* Rule ID
* Rule description
* Severity
* Event ID
* Event channel
* Process information
* Network information
* Authentication information

This allowed individual events to be investigated in context rather than simply viewing isolated log entries.

---

## 📈 Example Detection Results

| Activity                  | Telemetry Source      | Detection                       |
| ------------------------- | --------------------- | ------------------------------- |
| Nmap reconnaissance       | Suricata / UFW        | Network reconnaissance alert    |
| SSH brute-force           | UFW / SSH logs        | Authentication failure activity |
| Windows brute-force       | Windows Security Logs | Event ID 4625                   |
| Successful authentication | Windows Security Logs | Event ID 4624                   |
| Process activity          | Sysmon                | Process telemetry               |
| Process access            | Sysmon                | Event ID 10                     |
| PowerShell activity       | Windows / Sysmon      | Endpoint telemetry              |
| AD authentication         | Security / AD         | Authentication investigation    |
| Remote Windows access     | Windows Security Logs | Remote access telemetry         |

---

## 🖥️ Final SOC View

The final environment provides centralized visibility across:

```text
Kali Linux
   ↓
Network Activity

Ubuntu
   ↓
Firewall + Suricata

Windows Server
   ↓
Active Directory + Security Events + Sysmon

Windows 11
   ↓
Endpoint + Sysmon + Security Events

Wazuh
   ↓
Centralized Detection + Investigation
```

---

## 🧑‍💻 SOC Analyst Triage & Incident Escalation

The laboratory was also used to demonstrate a simplified **Tier 1 SOC workflow**.

Instead of only observing an alert, the analyst performs initial triage, validates the activity, reviews supporting telemetry, classifies the event and escalates the case with recommended response actions.

### Case 01 — Network Flood / DoS Activity

Attack generated from Kali Linux.

![Kali DDoS Imitation](screenshots/14-kali-ddos-imitation.png)

**Alert:** High-volume network traffic detected
**Source:** Kali Linux
**Target:** Ubuntu Server
**Telemetry:** Suricata / UFW / Wazuh

**Triage:** Reviewed source IP, destination, traffic volume, timestamps and related network alerts.

**Classification:** Suspicious Network Activity — High

**Tier 1 Action:** Escalate to SOC Tier 2 with supporting evidence.

**Recommended Response:**

* Block the source IP at the firewall.
* Restrict unnecessary exposed ports.
* Review traffic patterns and affected services.
* Continue monitoring for repeated activity.

**Escalation:** SOC Tier 2 / Network Security

![Wazuh Alert Network Telemetry](screenshots/15-wazuh-alert-network-telemetry.png)

![Detailed Log Network Telemetry](screenshots/16-detailed-log-network-telemetry.png)

---

### Case 02 — Windows Brute-Force Attempt

**Alert:** Multiple failed authentication attempts detected
**Source:** Kali Linux
**Target:** WinUser1
**Telemetry:** Windows Security Logs / Wazuh
**Event ID:** 4625

**Triage:** Reviewed the source IP, targeted account, number of failed attempts and timestamps. Checked whether a successful authentication followed the failed attempts.

**Classification:** Suspected Credential Attack — High

**Tier 1 Action:** Escalate to SOC Tier 2 after confirming repeated authentication failures.

**Recommended Response:**

* Block or restrict the source IP where appropriate.
* Reset or temporarily disable the affected account if compromise is suspected.
* Review successful logons following the failed attempts.
* Apply account lockout / authentication protection policies.
* Investigate additional activity from the same source.

**Escalation:** SOC Tier 2 / Identity & Access Security

![Wazuh Alert Authentication Events](screenshots/17-wazuh-alert-authentication-events.png)

---

### Case 03 — Network Port Scanning

![Network Port Scanning](screenshots/18-network-port-scanning.png)

**Alert:** Network reconnaissance detected
**Source:** Kali Linux
**Target:** Ubuntu Server / Windows endpoints
**Telemetry:** Suricata / UFW / Wazuh

**Triage:** Reviewed source IP, destination hosts, scanned ports and timestamps. Correlated Suricata alerts with firewall events to confirm reconnaissance activity.

**Classification:** Network Reconnaissance — Medium

**Tier 1 Action:** Document findings and escalate to SOC Tier 2 if the source is unauthorized or reconnaissance is followed by additional suspicious activity.

**Recommended Response:**

* Restrict unnecessary exposed services.
* Block the source IP if appropriate.
* Review firewall rules and externally accessible ports.
* Monitor the source for subsequent exploitation attempts.
* Correlate the activity with endpoint authentication and process telemetry.

**Escalation:** SOC Tier 2 / Network Security

![Nmap Suricata Wazuh](screenshots/19-nmap-suricata-wazuh.png)

---

## 🎯 Engineering Outcomes

This project simulates the practical day-to-day workflow of a Tier-1/Tier-2 SOC Analyst and Detection Engineer:

$$\text{Build} \longrightarrow \text{Collect} \longrightarrow \text{Detect} \longrightarrow \text{Investigate} \longrightarrow \text{Hunt} \longrightarrow \text{Validate}$$

Through active threat simulation, this lab provides evidence-based validation for critical corporate defense skills:
* **Telemetry Pipeline Design:** Setting up central ingestion for distributed systems across Linux and Windows Active Directory boundaries.
* **High-Fidelity Triage:** Distinguishing between routine system logs and actual indicators of compromise (IoCs) to prevent alert fatigue.
* **Incident Escalation & Hunting:** Tracing an adversarial event from the initial network scan down to the exact malicious parent process ID.

---

## 📚 Documentation

The complete technical implementation is documented in:

[`FULL-GUIDE.pdf`](FULL-GUIDE.pdf)

The guide contains the detailed installation, configuration, detection engineering, attack simulation and validation procedures used to build the laboratory from the ground up.



---

## 🔐 Disclaimer

All security testing demonstrated in this project was performed inside an isolated laboratory environment created for educational and defensive security purposes.

The attack techniques were used only to generate controlled telemetry and validate detection, investigation and response capabilities.


