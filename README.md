# Open-Source-SOC-Home-Lab-v1

This guide walks you through building a **complete open-source SOC** using Wazuh, Graylog, MISP, Cortex, TheHive, and Velociraptor. You will integrate multiple log sources, perform threat hunting, incident management, and practice DFIR in a real-world environment.
<img width="1135" height="724" alt="image" src="https://github.com/user-attachments/assets/018c62e5-e58d-4f10-bf69-bc211c7f6952" />

---

## 🎯 What You Will Learn

- Build an **open-source SOC** stack:  
  [Wazuh](https://documentation.wazuh.com/), [Graylog](https://go2docs.graylog.org/), [MISP](https://www.misp-project.org/), [Cortex](https://www.cortex-cert.eu/), [TheHive](https://thehive-project.org/), [Velociraptor](https://docs.velociraptor.app/).  
- Collect logs from **Windows, Linux, Cloud, Syslog**.  
- Perform **log analysis, correlation, dashboards**.  
- Use **MISP** for threat intelligence.  
- Practice **DFIR & Threat Hunting** with Velociraptor.  

---

## 💻 Hardware Requirements

- **CPU**: 16 cores  
- **RAM**: 32 GB  
- **Disk**: 100 GB+ SSD  
- **Network**: Stable Internet connection  
- **Virtualization**: [VMware Workstation](https://www.vmware.com/products/workstation-pro.html) (or VirtualBox/Proxmox/ESXi alternatives)  

---

## 🧩 Lab Architecture

### 🔹 Log Sources
- **Windows Server** – Install [Wazuh agent](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package.html)  
- **Linux Server** – Install [Wazuh agent (Linux)](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package.html)  
- **Cloud Resources** – Configure [AWS](https://documentation.wazuh.com/current/amazon/), [Azure](https://documentation.wazuh.com/current/azure/), [GCP](https://documentation.wazuh.com/current/google/) integrations  
- **Syslog Devices** – Forward logs from firewalls, routers, switches, proxies  

---

### 🔹 Core SOC Components

1. **Wazuh Manager (Log Analysis)**  
   - Install [Wazuh Manager](https://documentation.wazuh.com/current/installation-guide/open-distro/all-in-one-deployment.html)  
   - Collect logs from agents and Syslog sources  

2. **Graylog + Wazuh Indexer (Log Ingestion & Storage)**  
   - Setup [Graylog](https://go2docs.graylog.org/current/getting-started.html)  
   - Configure [Wazuh Indexer](https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/index.html) for log storage  

3. **Wazuh Dashboard (Visualization)**  
   - Install [Wazuh Dashboard](https://documentation.wazuh.com/current/installation-guide/wazuh-dashboard/index.html)  
   - Build detection dashboards & SIEM-style views  

4. **MISP (Threat Intelligence)**  
   - Install [MISP](https://misp.github.io/MISP/)  
   - Share & enrich IOCs (Indicators of Compromise)  

5. **Cortex + TheHive (Incident Management)**  
   - Install [TheHive](https://thehive-project.org/download.html)  
   - Setup [Cortex](https://www.strangebee.com/cortex/) for automated analysis  
   - Connect MISP → Cortex → TheHive for case management  

6. **Velociraptor (DFIR & Threat Hunting)**  
   - Install [Velociraptor](https://docs.velociraptor.app/getting-started/)  
   - Perform endpoint hunts and forensic analysis  

7. **n8n (Automation & Orchestration)**  
   - Install [n8n](https://docs.n8n.io/getting-started/installation/)  
   - Automate SOC workflows between tools  

---

## ⚡ Setup Flow

1. Deploy Wazuh Manager, Indexer & Dashboard.  
2. Connect **Windows/Linux/Cloud/Syslog agents**.  
3. Forward logs → **Graylog / Wazuh Indexer**.  
4. Integrate **MISP** for IOC enrichment.  
5. Enable **TheHive + Cortex** for incident triage.  
6. Add **Velociraptor** for threat hunting & DFIR.  
7. Use **n8n** to automate alerts, ticketing, and enrichment.  

---

## 📚 Useful References

- 🔹 [Wazuh Documentation](https://documentation.wazuh.com/)  
- 🔹 [Graylog Docs](https://go2docs.graylog.org/)  
- 🔹 [MISP Project](https://www.misp-project.org/)  
- 🔹 [TheHive Project](https://thehive-project.org/)  
- 🔹 [Cortex Analyzer](https://www.strangebee.com/cortex/)  
- 🔹 [Velociraptor Docs](https://docs.velociraptor.app/)  
- 🔹 [n8n Automation](https://docs.n8n.io/)  

---

✅ With this lab, you’ll have a **fully functional SOC environment** to practice **SIEM, threat intelligence, incident response, and DFIR**—all with **open-source tools**.
