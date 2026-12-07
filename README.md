# Home-Cybersecurity-Lab
Designed and implemented a hands-on SOC Analyst home lab using VirtualBox, Kali Linux, Ubuntu Server, and Windows 11 to simulate real-world cyber threats, monitor security events, analyze system logs, detect suspicious activities, investigate security incidents, and develop practical SIEM skills.

## Lab Architecture

| Component | Operating System | Role | Purpose |
|:---:|:---:|:---:|:---|
| Kali Linux | Kali Linux | Attacker / Security Testing | Network reconnaissance and authorized security testing |
| Ubuntu Server | Ubuntu Server 22.04 | Linux Server | Server administration and log analysis |
| Windows 11 | Windows 11 | Victim / Endpoint | Endpoint monitoring and event collection |
| VirtualBox | Windows 11 Host | Hypervisor | Virtual machine management |
| Network | Host-Only | Isolated Network | Communication between lab machines |

## Virtualized Cybersecurity Lab Infrastructure Architecture
             HOST COMPUTER
                   │
               VirtualBox
                   │
           Host-Only Network
                   │
       ┌───────────┼───────────┐
       │           │           │
      Kali       Ubuntu      Windows
       │           │           │
       └───────────┼───────────┘
              Communication
