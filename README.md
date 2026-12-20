# Kali SOC Deployment  (in progress)

An enhanced, Ansible-driven solution for deploying a comprehensive Security Operations Center (SOC) using Kali Linux. This project aims to simplify and modernize SOC deployment, addressing the limitations found in previous solutions like [Kali Purple](https://gitlab.com/kalilinux/kali-purple/documentation).

## 🚀 Project Overview

While the developers behind Kali Purple introduced a "SOC-in-a-box" concept, it has seen limited updates since 2024 and lacks clear deployment instructions. This project seeks to provide:

- **Ansible Automation**: Leverages Ansible to automate deployment, reduce errors, and minimize manual configuration.
- **Clear Deployment Instructions**: Step-by-step guidance for setting up the SOC environment. (Coming Soon)
- **Modernized Architecture**: A restructured deployment approach for improved scalability and maintainability.  Kali nodes are built on Kali Linux 2026.3.
- **NIST Cyber Security Framework 2.0 Compliance**:  A redistribution of capabilities to better align with CSF v2.0.

## 🏗️ SOC Architecture Diagram
![Kali Purple SOC v2.0 Architecture](images/Kali-Purple-2025.1-Architecture-Draft.png)

## 🧰 Features

- **Automated Deployment** using Ansible playbooks
- **Support for Air-Gapped Labs** or Internet-connected environments (Coming Soon)
- **Integrated Security Tools** such as (not an all-inclusive list):
  - Suricata (IDS)
  - Zeek (network analysis)
  - Kibana / Elasticsearch (log analysis)
  - Arkime (full packet capture)
  - Elastic Security (Endpoint Detection and Response)
- **Modular Architecture** for easy customization and extensibility (Coming Soon)

## 📋 Prerequisites

Before deploying, make sure you have:

- A server running Proxmox (min 8 cores, 64GB RAM, 1TB HDD).  This project is built with Proxmox version 9.3.1
    * (currently working to reduce the system requirements)
- **Ansible** installed (instructions [included](kali-soc-phoenix_installation.md) for building the Ansible Control Node)
- Internet access
    * Air-gapped solution requires Internet access to build the local package/image repositories

## 📦 Node Structure

[DEPLOY Node (kali-soc-phoenix)](kali-soc-phoenix_installation.md)
- Serves as the Ansible Control Node for SOC deployment (not included in SOC operations)
- Debian Linux 13 (Trixie) operating system

PROTECT Node (byzantium)
- Serves as the SOC gateway
- OPNsense 26.7 "Xenial Xenops" firewall operating system

DETECT Node (kali-purple)
- The heart of the SOC
- Central Elastic SIEM node
- Kibana Web Front End
- Based on Kali Linux 2026.3

IDENTIFY Node (kali-violet)
- Threat Intelligence central node via OpenCTI
- Case Management via TheHive (optional)
- SOC authentication services via KeyCloak (optional)
- Asset Management via NetBox (optional)
- Based on Kali Linux 2026.3

RESPOND Master Node (kali-eminence)
- Central correlation of network analysis metadata and NIDS alerts (from Suricata IDS and Zeek NSM)
- Central aggregation of PCAP data via Arkime
- Based on Kali Linux 2026.3

**_NEW_** - RESPOND Forward Node (kali-royal)
- Network sensor services via Zeek NSM, Suricata IDS, Yara
- Control node for deployed Elastic Security EDR via Elastic Fleet Server
- Based on Kali Linux 2026.3

**_NEW_** - (OPTIONAL) Local Package Repository (kali-amethyst)
- Offline APT mirror for internal SOC usage
- Based on Kali Linux 2026.3

**_NEW_** - (OPTIONAL) Local Docker Image Repository/Docker Control Node (kali-plum)
- Provides installation source facilitating further SOC customization
- Central Docker control point for all Docker hosts throughout SOC via Portainer
- Based on Kali Linux 2026.3

**_NEW_** - (OPTIONAL) SOC Services Node (kali-indigo)
- Docker host for customized SOC support services (e.g. team communications, storage, wiki)
- Based on Kali Linux 2026.3

## ⚙️ Installation
See the [wiki](https://github.com/phybroptyx/kali-soc-deployment/-/wikis/home) for installation instructions.
## 🛠️ Usage

## 🧩 Configuration

## 📦 Directory Structure

## 🗺️ Roadmap

✅ Phase 1: Core VM Deployment (In Progress)

  - [ ] Create VMs in Proxmox
  - [ ] Set up PROTECT Node (byzantium)
  - [ ] Set up DETECT Node (kali-purple)
  - [ ] Set up IDENTIFY Node (kali-violet)
  - [ ] Set up RESPOND Node (kali-eminence)

---

🛠️ Phase 2: Enhancements & Expansion (In Progress)

- [x] Set Ansible Control Node (kali-phoenix)
- [ ] Provide Air-gapped optional deployment configuration
- [ ] Configure Support, Analysis, and Test/Dev enclaves
- [ ] Set up local Linux Package Repository (kali-amethyst)
- [ ] Set up local Docker Image Repository/Control Node (kali-plum)
- [ ] Set up forward RESPOND Node (kali-royal)
- [ ] Realign RESPOND node services/capabilities (eminence/royal/violet/purple)
- [ ] Set Elastic Package Repository (kali-plum)
- [ ] Set up SOC Services Node (kali-indigo)

---

🔄 Future/Community Wishlist

- [ ] Pre-configured profiles (e.g., Red Team Lab, Enterprise SOC)
- [ ] Documentation site with usage walkthroughs
- [ ] Restore and backup scripts (toward CSF Recover function)

## 🤝 Contributing

## 📄 License

## 🙏 Acknowledgments
