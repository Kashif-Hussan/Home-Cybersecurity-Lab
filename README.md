# Home-Cybersecurity-Lab
Designed and implemented a hands-on SOC Analyst home lab using VirtualBox, Kali Linux, Ubuntu Server, and Windows 11 to simulate real-world cyber threats, monitor security events, analyze system logs, detect suspicious activities, investigate security incidents, and develop practical SIEM skills.

## Lab Architecture

| Component | Operating System | Role | IP Address | Tools / Technologies | Purpose |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Kali Linux | Kali Linux | Attacker / Security Testing | `192.168.56.10` | Nmap, Hydra | Network reconnaissance and authorized security testing |
| Ubuntu Server | Ubuntu Server 22.04 | Linux Server | `192.168.56.20` | SSH, UFW, Linux Logs | Server administration and log analysis |
| Windows 10 | Windows 10 | Victim / Endpoint | `192.168.56.30` | Sysmon, Event Viewer | Endpoint monitoring and event collection |
| VirtualBox | Windows 10 Host | Hypervisor | `192.168.56.1` | Oracle VirtualBox | Virtual machine management |
| Network | Host-Only | Isolated Network | `192.168.56.0/24` | VirtualBox Host-Only Adapter | Communication between lab machines |
