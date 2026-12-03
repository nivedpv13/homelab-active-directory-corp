# Enterprise Active Directory Lab (`corp.local`) — Phase 2

This repository documents Phase 2 of my cybersecurity home lab: deploying an on-premises Active Directory Domain Services (AD DS) environment and integrating a Windows 11 Enterprise endpoint inside an isolated virtual network. The goal is to establish realistic enterprise identity, DNS, and authentication telemetry for downstream SOC L1 detection engineering.

> **Previous Phase:** [Phase 1 — OPNsense Perimeter Firewall & Segmented Lab Network]((https://github.com/nivedpv13/homelab-architecture-opnsense))

---

## 1. Network & Infrastructure Topology

All virtual machines run inside VirtualBox on an isolated internal virtual switch (`intnet`, `192.168.2.0/24`) routed through OPNsense. This isolates Active Directory authentication traffic from the physical host network while enabling controlled internet access for updates and telemetry tooling.

```text
[Physical Host / WAN: 192.168.18.0/24]
                 │
       ┌─────────▼─────────┐
       │ OPNsense Firewall │  WAN: 192.168.18.x (Bridged)
       │   192.168.2.1/24  │  LAN: intnet (Internal Network)
       └─────────┬─────────┘
                 │  intnet (192.168.2.0/24)
        ┌────────┴────────┐
        ▼                 ▼
┌───────────────┐ ┌───────────────┐
│     DC-01     │ │     WS01      │
│ 192.168.2.10  │ │ 192.168.2.20  │
│ Win Svr 2022  │ │ Win 11 Ent.   │
│ AD DS + DNS   │ │ Domain Client │
└───────────────┘ └───────────────┘
```

| Hostname | Role | Operating System | IPv4 Address | Preferred DNS | Network Segment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OPNsense** | Gateway / Firewall | FreeBSD (OPNsense) | `192.168.2.1/24` | Upstream (`8.8.8.8`, `1.1.1.1`) | `intnet` (LAN) |
| **DC-01** | Domain Controller / DNS | Windows Server 2022 Standard | `192.168.2.10/24` | `127.0.0.1` (Alt: `192.168.2.1`) | `intnet` (LAN) |
| **WS01** | Enterprise Workstation | Windows 11 Enterprise | `192.168.2.20/24` | `192.168.2.10` (Blank Alt) | `intnet` (LAN) |

---

## 2. Identity & Organizational Unit (OU) Design

The `corp.local` forest is structured around departmental Organizational Units and role-based security groups rather than flat default containers. This mirrors enterprise least-privilege administration and prepares the directory for targeted Group Policy Objects (GPOs) and privileged-account monitoring.

* **Root Forest / Domain:** `corp.local` hosted on `DC-01`.
* **Departmental OUs:** Created `It_department`, `hr_department`, and `finances_deptmnt` with two standard domain user accounts provisioned per department.
* **Security Group (`it_security`):** Groups IT personnel separately from standard business users to simulate role-based access control (RBAC) and privilege-escalation detection scenarios.
* **Endpoint Container (`Computers`):** Verified `WS01` machine account registration upon domain binding.

---

## 3. Engineering Challenges & Troubleshooting Log

Building and binding the domain surface-tested several real-world Windows and DNS behaviors relevant to enterprise administration and incident triage:

* **Internal DNS Isolation (`SRV` Record Resolution):** Pointing `WS01`'s Preferred DNS strictly to `192.168.2.10` with a blank Alternate DNS ensured `_ldap` and `_kerberos` SRV queries never leaked to external resolvers.
* **Offline Windows 11 Enterprise OOBE:** Bypassed cloud Entra ID sign-in enforcement during initial provisioning to establish a local administrator baseline before domain binding.
* **UAC Token Filtering & Automated Domain Join:** Resolved local privilege elevation (`Access is denied`) and Secure Desktop input capture by executing `Add-Computer` from an elevated PowerShell session with a scripted `PSCredential` object, followed by cleaning up plaintext command history.

---

## 4. Verification & Security Baseline Evidence

Each milestone was validated at the network, directory, and endpoint privilege layers before proceeding to SIEM onboarding:

### A. Layer 3 & Active Directory DNS Resolution (`WS01`)
Verified ICMP reachability to `192.168.2.10` and confirmed `DC-01` cleanly resolves `corp.local` DNS records prior to domain binding.

![WS01 DNS Verification](screenshots/01-ws01-dns-verification.png)

### B. Directory Object & OU Structure (`DC-01`)
Confirmed departmental OUs, user objects, and the newly joined `WS01` computer account inside Active Directory Users and Computers (ADUC).

![ADUC Structure](screenshots/02-aduc-ou-computers.png)

### C. Domain User Authentication & Least-Privilege Token (`WS01`)
Validated domain logon via `corp\karthik` and confirmed `Medium Mandatory Level` standard user privileges via `whoami /all` (generating Windows Security Events `4624` and `4768` on `DC-01`).

![WS01 Domain Logon](screenshots/03-ws01-domain-logon-whoami.png)

---

## 5. Next Phase Roadmap

* **Phase 3A — Lateral Network Segmentation:** Configure OPNsense firewall rules to block `192.168.2.0/24` from initiating connections to `192.168.18.0/24` while preserving controlled internet and SIEM ingestion paths.
* **Phase 3B — SIEM & Endpoint Telemetry:** Deploy Sysmon and Elastic Agent across `WS01` and `DC-01`, forward OPNsense syslog, and ingest telemetry into Elasticsearch & Kibana.
* **Phase 3C — Threat Advisory Simulation & Detection:** Replicate real-world attacker TTPs (discovery, encoded execution, lateral movement) and document KQL/EQL detection queries.
