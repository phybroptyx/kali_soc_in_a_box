# Kali Purple SOC-in-a-Box  (in progress)

An Ansible-driven project that deploys a Security Operations Center (SOC) on a single Proxmox server. It builds on the SOC-in-a-box idea from [Kali Purple](https://gitlab.com/kalilinux/kali-purple/documentation).

> **Where Kali Purple fits:** Kali Purple refers to the tools on the operator console (kali-operator-1), the workstation an analyst uses. The SOC servers run Debian 13, and the firewall runs OPNsense.

> **Status:** In progress. The playbooks currently create the VMs, set up the operator console (kali-operator-1) and firewall (byzantium), and update all nodes. The SOC software is being published in stages, so this is not a working SOC yet.

## 🚀 Project Overview

While the developers behind Kali Purple introduced a "SOC-in-a-box" concept, it has seen limited updates since 2024 and lacks clear deployment instructions. This project seeks to provide:

- **Ansible Automation**: Leverages Ansible to automate deployment, reduce errors, and minimize manual configuration.
- **Clear Deployment Instructions**: Step-by-step guidance, starting with the [Ansible Control Node](kali-soc-phoenix_installation.md). Node guides are coming soon.
- **Modernized Architecture**: A restructured deployment approach for improved scalability and maintainability.  SOC servers run Debian 13, and the operator console runs Kali Linux 2026.4.
- **NIST Cyber Security Framework 2.0 Compliance**:  A redistribution of capabilities to better align with CSF v2.0.

## 🏗️ SOC Architecture Diagram
![Kali SOC Architecture (draft)](images/Kali-SOC-2027-Architecture-Draft.png)

*Draft diagram. It still shows the earlier node names with a "kali-" prefix, and does not show kali-operator-1 or indigo.*

## 🧰 Features

- **Automated Deployment** using Ansible playbooks (In Progress)
- **Support for Air-Gapped Labs** or Internet-connected environments (Coming Soon)
- **Integrated Security Tools** (Planned; not an all-inclusive list):
  - Suricata (IDS)
  - Zeek (network analysis)
  - Kibana / Elasticsearch (log analysis)
  - Arkime (full packet capture)
  - Elastic Security (Endpoint Detection and Response)
- **Modular Architecture** for easy customization and extensibility (Coming Soon)

## 📋 Prerequisites

Before deploying, make sure you have:

- A server running Proxmox.  This project is built with Proxmox version 9.3.1.  For the 4-node deployment:

    | | Minimum | Comfortable |
    |---|---|---|
    | CPU | 8 cores | 12 cores |
    | RAM | 64 GB | 96 GB |
    | Storage | 1 TB SSD, thin-provisioned | 2 TB NVMe |

    * The VMs allocate 56 GB RAM and up to 764 GB of disk.  Larger deployments need more.
- **Ansible** installed (instructions [included](kali-soc-phoenix_installation.md) for building the Ansible Control Node)
- Internet access
    * Air-gapped solution requires Internet access to build the local package/image repositories

## 📦 Node Structure

[DEPLOY Node (kali-soc-phoenix)](kali-soc-phoenix_installation.md)
- Serves as the Ansible Control Node for SOC deployment (not included in SOC operations)
- Debian Linux 13 (Trixie) operating system

[PROTECT Node (byzantium)](byzantium_installation.md)
- Serves as the SOC gateway
- OPNsense 26.7 "Xenial Xenops" firewall operating system

Operator Console (kali-operator-1)
- Used to set up the firewall, then stays as the first analyst workstation
- Home of the Kali Purple tools (Coming Soon)
- Can be left out with `deploy_operator_console: false`
- Based on Kali Linux 2026.4

DETECT Node (purple)
- The heart of the SOC
- Central Elastic SIEM node
- Kibana Web Front End
- Fleet Server for Elastic Agents on SOC-internal systems
- Debian 13 (Trixie)

IDENTIFY Node (violet)
- Threat Intelligence central node via OpenCTI
- Case Management via TheHive (optional)
- SOC authentication services via KeyCloak (optional)
- Asset Management via NetBox (optional)
- Debian 13 (Trixie)

RESPOND Master Node (eminence)
- Central correlation of network analysis metadata and NIDS alerts (from Suricata IDS and Zeek NSM)
- Central aggregation of PCAP data via Arkime
- Debian 13 (Trixie)

**_NEW_** - RESPOND Forward Node (royal)
- Network sensor services via Zeek NSM, Suricata IDS, Yara
- Fleet Server for Elastic Agents on monitored partner hosts outside the SOC
- Debian 13 (Trixie)

**_NEW_** - (OPTIONAL) Local Package Repository (amethyst)
- Offline APT mirror for internal SOC usage
- Debian 13 (Trixie)

**_NEW_** - (OPTIONAL) Local Docker Image Repository/Docker Control Node (plum)
- Provides installation source facilitating further SOC customization
- Central Docker control point for all Docker hosts throughout SOC via Portainer
- Debian 13 (Trixie)

**_NEW_** - (OPTIONAL) SOC Services Node (indigo)
- Docker host for customized SOC support services (e.g. team communications, storage, wiki)
- Debian 13 (Trixie)

## ⚙️ Installation

1. Create the SOC networks, build the Ansible Control Node and onboard Proxmox by following the [kali-soc-phoenix guide](kali-soc-phoenix_installation.md).
2. Finish with the guide's Project Setup section, which clones this repository, creates your settings and starts the deployment.
3. When the deployment pauses, follow the [byzantium guide](byzantium_installation.md) to install the firewall.

## 🛠️ Usage

Run these from the project folder on kali-soc-phoenix:

| Command | Purpose |
|---|---|
| `ansible-playbook -i inventory/inventory.ini playbooks/preflight.yml --ask-vault-pass` | Check settings and Proxmox without changing anything |
| `ansible-playbook -i inventory/inventory.ini playbooks/site.yml --ask-vault-pass` | Build the environment, or continue an interrupted build |
| `ansible-playbook -i inventory/inventory.ini playbooks/update_soc_nodes.yml --ask-vault-pass` | Start and update the SOC nodes |
| `ansible-playbook -i inventory/inventory.ini playbooks/teardown.yml --ask-vault-pass` | Delete the SOC VMs and their snapshots, after a confirmation |

Existing VMs are never changed or deleted once they are complete. To rebuild one, delete it in Proxmox and run `site.yml` again.

## 🧩 Configuration

| File | Purpose | In Git |
|---|---|---|
| `inventory/inventory.ini` | IP addresses of Proxmox and the SOC nodes | No |
| `inventory/group_vars/all/10_defaults.yml` | Project defaults and software versions | Yes |
| `inventory/group_vars/all/20_nodes.yml` | VM IDs, sizes and addresses | Yes |
| `inventory/group_vars/all/90_local.yml` | Your Proxmox node, storage, bridges, VM sizes and options; overrides the defaults | No |
| `inventory/group_vars/all/vault.yml` | Passwords and API token, encrypted with Ansible Vault | No |

Create the three untracked files from the templates beside them. The Project Setup section of the [guide](kali-soc-phoenix_installation.md) has the commands.

## 📦 Directory Structure

```text
kali_soc_in_a_box/
├── ansible.cfg                          Ansible settings
├── byzantium_installation.md            Firewall guide
├── group_vars/                          Holds the generated global_vars.yml
├── images/                              Architecture diagram
├── inventory/
│   ├── inventory_template.ini           Copy to inventory.ini
│   └── group_vars/all/
│       ├── 10_defaults.yml              Project defaults
│       ├── 20_nodes.yml                 VM IDs, sizes and addresses
│       ├── 90_local.yml.example         Copy to 90_local.yml
│       └── vault.yml.example            Copy to vault.yml and encrypt
├── kali-soc-phoenix/_images/            Screenshots for the guide
├── kali-soc-phoenix_installation.md     Ansible Control Node guide
├── playbooks/                           Start with site.yml
├── roles/                               Roles used by the playbooks
├── templates/global_vars.j2             Template for global_vars.yml
├── LICENSE
└── tools.xlsx                           Kali Purple tool list (upstream)
```

## 🗺️ Roadmap

✅ Phase 1: Core VM Deployment (In Progress)

  - [x] Create VMs in Proxmox
  - [x] Set up PROTECT Node (byzantium)
  - [ ] Set up DETECT Node (purple)
  - [ ] Set up IDENTIFY Node (violet)
  - [ ] Set up RESPOND Node (eminence)

---

🛠️ Phase 2: Enhancements & Expansion (In Progress)

- [x] Set Ansible Control Node (kali-soc-phoenix)
- [ ] Take a powered-off "golden" snapshot of the deployed SOC, with a reset option
- [ ] Separate the SOC capabilities from the operator console tools
- [ ] Provide Air-gapped optional deployment configuration
- [ ] Configure Support, Analysis, and Test/Dev enclaves
- [ ] Set up local Linux Package Repository (amethyst)
- [ ] Set up local Docker Image Repository/Control Node (plum)
- [ ] Set up forward RESPOND Node (royal)
- [ ] Realign RESPOND node services/capabilities (eminence/royal/violet/purple)
- [ ] Set Elastic Package Repository (plum)
- [ ] Set up SOC Services Node (indigo)

---

🔄 Future/Community Wishlist

- [ ] Pre-configured profiles (e.g., Red Team Lab, Enterprise SOC)
- [ ] Documentation site with usage walkthroughs
- [ ] Restore and backup scripts (toward CSF Recover function)

## 🤝 Contributing

Issues and pull requests are welcome. Never include API tokens, passwords, private keys or firewall exports.

## 📄 License

Copyright (C) 2025-2026 phybroptyx

This project is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, version 3. It is distributed without any warranty. See [LICENSE](LICENSE) for the full text.

This license does not cover `tools.xlsx`, which comes from the [Kali Purple](https://gitlab.com/kalilinux/kali-purple/documentation) project, or the third-party software this project installs, which keeps its own licenses. Product names and logos belong to their owners.

## 🙏 Acknowledgments

- The [Kali Purple](https://gitlab.com/kalilinux/kali-purple/documentation) developers, whose SOC-in-a-box concept this project builds on
