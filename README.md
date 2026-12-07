# Home-Cybersecurity-Lab
Designed and implemented a hands-on SOC Analyst home lab using VirtualBox, Kali Linux, Ubuntu Server, and Windows 11 to simulate real-world cyber threats, monitor security events, analyze system logs, detect suspicious activities, investigate security incidents, and develop practical SIEM skills.

## Objectives

* Build and configure multiple virtual machines.
* Create an isolated virtual network.
* Configure static IP addresses.
* Test communication between virtual machines.
* Practice Linux and Windows administration.
* Understand basic network troubleshooting.
* Document the complete lab environment.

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

## Tools & Technologies Used
- Virtualization: Oracle VirtualBox
- Operating Systems: Kali Linux, Ubuntu Server 22.04 LTS, Windows 11
- System Monitoring: Windows Event Viewer
- Command-Line Interfaces: Linux Terminal, Windows Command Prompt
- Networking: VirtualBox Host-Only Network
- Documentation & Version Control: Git, GitHub
