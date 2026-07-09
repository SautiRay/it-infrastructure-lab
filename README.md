# 🖥️ IT Infrastructure Lab

> **Complete enterprise IT infrastructure deployment using VMware, Windows Server 2025, Ubuntu Server, pfSense, GLPI, Netbox, Zabbix, Ansible & Python**

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![VMware](https://img.shields.io/badge/VMware-Workstation%2026H1-blue)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2025-0078D4?logo=windows)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Project Phases](#project-phases)
- [Network Design](#network-design)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)

---

## 🎯 Overview

This project simulates a **complete enterprise IT infrastructure** deployed on a single workstation using VMware virtualization. It covers the full spectrum of IT operations: system administration, network management, monitoring, automation, and development.

The project is structured in **3 progressive phases**, each adding a new layer of complexity and demonstrating additional skills relevant to real-world IT environments.

**Target roles:** System Administrator · Network Administrator · IT Operations · DevOps Junior · Helpdesk L2/L3

---

## 🏗️ Architecture

## 🏗️ Network Architecture

```mermaid
graph TD
    Internet((🌐 Internet)) -->|WAN / NAT| PF

    PF["🔒 pfSense — Firewall / Router
    Gateway: 192.168.100.1"]

    PF --> SW

    SW["⇄ Virtual LAN Switch — 192.168.100.0/24"]

    SW --> DC["🖥️ Windows Server 2025
    dc01 — 192.168.100.10
    Active Directory · DNS · DHCP · GPO"]

    SW --> GLPI["🐧 Ubuntu Server — GLPI
    srv-glpi — 192.168.100.20
    GLPI · OCS Inventory · MariaDB · Docker"]

    SW --> MON["🐧 Ubuntu Server — Monitor
    srv-monitor — 192.168.100.30
    Netbox · Zabbix · Ansible · PostgreSQL"]

    SW --> WC["💻 Windows 11 Pro
    pc-win — 192.168.100.100
    Domain member · OCS Agent"]

    SW --> LC["🐧 Ubuntu Desktop
    pc-linux — 192.168.100.101
    Linux workstation · OCS Agent"]

    style PF fill:#7f1d1d,stroke:#ef4444,color:#fff
    style SW fill:#1e3a5f,stroke:#3b82f6,color:#bfdbfe
    style DC fill:#0c1a3a,stroke:#0078d4,color:#93c5fd
    style GLPI fill:#0a2a1a,stroke:#16a34a,color:#86efac
    style MON fill:#1a0a2a,stroke:#9333ea,color:#d8b4fe
    style WC fill:#0c1a3a,stroke:#38bdf8,color:#bae6fd
    style LC fill:#0a1a0a,stroke:#f59e0b,color:#fde68a
    style Internet fill:#1e293b,stroke:#64748b,color:#f1f5f9
```

---

## 🛠️ Technologies

### Virtualization
| Tool | Version | Role |
|------|---------|------|
| VMware Workstation Pro | 26H1 | Hypervisor |

### Network & Security
| Tool | Role |
|------|------|
| pfSense | Firewall, NAT, DHCP, DNS |
| VLANs | Network segmentation |

### Systems
| Tool | Version | Role |
|------|---------|------|
| Windows Server | 2025 | Active Directory, DNS, DHCP |
| Ubuntu Server | 24.04 LTS | Application server |
| Windows 11 Pro | 24H2 | Client workstation |

### IT Management
| Tool | Role |
|------|------|
| GLPI | Helpdesk & Asset Management |
| OCS Inventory NG | Automated hardware/software inventory |
| Netbox | IPAM & Network Documentation (DCIM) |
| Zabbix | Infrastructure Monitoring & Alerting |

### Automation & Development
| Tool | Role |
|------|------|
| Ansible | Infrastructure automation |
| PowerShell | Windows administration scripts |
| Bash | Linux administration scripts |
| Python | API integration & dashboard |
| Docker | Service containerization |

---

## 🚀 Project Phases

### ✅ Phase 1 — Core Infrastructure
> **Status:** 🔄 In Progress

**Goal:** Deploy the foundational infrastructure components

- [ ] VMware network configuration (VMnet)
- [ ] pfSense firewall deployment and configuration
- [ ] Windows Server 2025 — Active Directory domain setup
- [ ] DNS & DHCP configuration
- [ ] Group Policy Objects (GPO)
- [ ] Ubuntu Server — GLPI & OCS Inventory deployment
- [ ] OCS agent installation on client machines
- [ ] GLPI-OCS synchronization
- [ ] Network diagram documentation

📁 [Phase 1 Documentation](./phase1-core-infrastructure/)

---

### 🔜 Phase 2 — Monitoring & Automation
> **Status:** 📅 Planned

**Goal:** Add monitoring, network documentation, and automation

- [ ] Netbox deployment (IPAM/DCIM)
- [ ] IP address space documentation
- [ ] Zabbix monitoring server
- [ ] CPU, RAM, storage, and availability alerts
- [ ] Ansible playbooks for server configuration
- [ ] Bash & PowerShell automation scripts
- [ ] Automated backup system

📁 [Phase 2 Documentation](./phase2-monitoring-automation/)

---

### 🔜 Phase 3 — Development & API Integration
> **Status:** 📅 Planned

**Goal:** Develop Python applications integrating GLPI and Netbox APIs

- [ ] Python application — GLPI API integration
- [ ] Python application — Netbox API integration
- [ ] Features: list assets, search computers, create tickets
- [ ] Web dashboard: tickets, users, server status, backups
- [ ] REST API documentation
- [ ] Docker containerization of services

📁 [Phase 3 Documentation](./phase3-python-api/)

---

## 🌐 Network Design

### IP Addressing Plan

| Network | Subnet | Role |
|---------|--------|------|
| WAN | DHCP (NAT) | Internet access via VMware NAT |
| LAN | 192.168.100.0/24 | Internal enterprise network |
| Management | 192.168.100.1 | pfSense LAN gateway |

### Virtual Machines

| VM | IP Address | RAM | Role |
|----|-----------|-----|------|
| pfSense | 192.168.100.1 | 512 MB | Firewall / Router |
| Windows Server 2025 | 192.168.100.10 | 4 GB | Domain Controller |
| Ubuntu Server (GLPI) | 192.168.100.20 | 3 GB | GLPI + OCS Inventory |
| Ubuntu Server (Monitor) | 192.168.100.30 | 3 GB | Netbox + Zabbix |
| Windows 11 Client | 192.168.100.100 | 2 GB | Workstation |
| Ubuntu Client | 192.168.100.101 | 1 GB | Linux workstation |

---

## 🚦 Getting Started

### Prerequisites

- VMware Workstation Pro 26H1 (free for personal use)
- Windows Server 2025 ISO
- Ubuntu Server 24.04 LTS ISO
- pfSense ISO (free download from netgate.com)
- Windows 11 Pro ISO
- Minimum 32 GB RAM on host machine
- Minimum 200 GB free disk space

### Quick Start

```bash
# Clone this repository
git clone https://github.com/SautiRay/it-infrastructure-lab.git
cd it-infrastructure-lab

# Follow phase documentation
cd phase1-core-infrastructure
cat README.md
```

---

## 📚 Documentation

Each phase contains detailed documentation:

```
it-infrastructure-lab/
├── README.md                          # This file
├── phase1-core-infrastructure/
│   ├── README.md                      # Phase 1 overview
│   ├── 01-vmware-network-setup/       # VMware configuration
│   ├── 02-pfsense-setup/              # Firewall setup
│   ├── 03-windows-server-ad/          # Active Directory
│   ├── 04-glpi-ocs-deployment/        # GLPI & OCS
│   ├── screenshots/                   # Step-by-step screenshots
│   └── scripts/                       # Automation scripts
├── phase2-monitoring-automation/
│   ├── README.md
│   ├── 01-netbox-setup/
│   ├── 02-zabbix-setup/
│   ├── 03-ansible-playbooks/
│   └── scripts/
├── phase3-python-api/
│   ├── README.md
│   ├── glpi-api/
│   ├── netbox-api/
│   ├── dashboard/
│   └── requirements.txt
└── docs/
    ├── network-diagram.png
    └── architecture.md
```

---

## 💡 Skills Demonstrated

| Category | Skills |
|----------|--------|
| **Windows Administration** | Active Directory, DNS, DHCP, GPO, PowerShell |
| **Linux Administration** | Ubuntu Server, Bash scripting, service management |
| **Virtualization** | VMware Workstation, VM networking, snapshots |
| **Networking** | pfSense, VLANs, NAT, firewall rules, IP planning |
| **IT Management** | GLPI helpdesk, OCS Inventory, asset management |
| **Network Documentation** | Netbox IPAM, DCIM, infrastructure documentation |
| **Monitoring** | Zabbix, alerting, performance dashboards |
| **Automation** | Ansible playbooks, Bash, PowerShell scripts |
| **Development** | Python, REST API, web dashboard |
| **DevOps** | Docker, Git, GitHub, documentation |
| **Troubleshooting** | Dependency conflicts, network issues, containerization |

---

## 👤 Author

**SautiRay**

[![GitHub](https://img.shields.io/badge/GitHub-SautiRay-181717?logo=github)](https://github.com/SautiRay)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin)](https://linkedin.com/in/YOUR-LINKEDIN)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

> 💡 **Note:** This is a personal homelab project built for learning and portfolio purposes. All configurations follow real-world enterprise best practices.
