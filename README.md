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
- Virtualization:  Oracle VirtualBox
- Operating Systems:  Kali Linux, Ubuntu Server 22.04 LTS, Windows 11
- System Monitoring:  Windows Event Viewer
- Command-Line Interfaces:  Linux Terminal, Windows Command Prompt
- Networking:  VirtualBox Host-Only Network
- Documentation & Version Control:  Git, GitHub

  ## Project Implementation

1. **Virtualization Environment Setup:** Installed and configured Oracle VirtualBox to establish the virtualization environment.

2. **Operating System Deployment:** Downloaded ISO images and installed Kali Linux, Ubuntu Server 22.04 LTS, and Windows 11.

3. **Virtual Machine Configuration:** Created and configured three virtual machines, allocating appropriate CPU, RAM, and storage resources.

4. **Network Infrastructure Configuration:** Established an isolated Host-Only network in VirtualBox to enable secure communication between the virtual machines.

5. **IP Address Configuration:** Configured static IP addresses and subnet settings for each virtual machine to establish network communication.

6. **Network Connectivity Verification:** Performed connectivity tests using ICMP (ping) to verify communication between the virtual machines.

7. **System Administration & Command-Line Operations:** Practiced essential Linux and Windows commands for system management, network configuration, process monitoring, and troubleshooting.

8. **System Log Exploration:** Explored Linux system logs and Windows Event Viewer to understand operating system events and basic security monitoring.

9. **Technical Documentation:** Captured configuration screenshots, documented network settings, and created a virtualized infrastructure architecture diagram.

10. **Version Control & Project Publishing:** Organized project documentation, configuration details, and implementation evidence using Git and GitHub.

## Screenshots & Project Evidence

Screenshots will be added as the project progresses.

#### VirtualBox Configuration

See Screenshots/01-VirtualBox/

#### Kali Linux

See Screenshots/02-Kali-Linux/

#### Ubuntu Server

See Screenshots/03-Ubuntu-Server/

#### Windows 11

See Screenshots/04-Windows-11/

#### Network Testing

See Screenshots/05-Network-Testing/

#### Final Lab Setup

See Screenshots/06-Final-Setup/

## Learning Outcomes

Through this project, I gained practical experience in:

- **Virtualization:** Deploying, configuring, and managing virtual machines using Oracle VirtualBox.
- **Network Fundamentals:** Understanding Host-Only networking and communication between virtual machines.
- **IP Addressing & Subnetting:** Configuring static IP addresses and working with private IP address ranges.
- **Operating Systems:** Performing basic administration and command-line operations in Kali Linux, Ubuntu Server, and Windows 11.
- **Network Troubleshooting:** Verifying connectivity, testing communication, and diagnosing basic network issues.
- **Security Fundamentals:** Exploring basic network reconnaissance and understanding isolated lab environments.
- **Technical Documentation:** Recording configurations, capturing screenshots, and documenting project implementation and results.

  ## Disclaimer

This project was created for learning and practicing cybersecurity in a safe, controlled environment. All testing is performed only on virtual machines within my own lab. No systems or networks are tested without proper authorization.

The purpose of this lab is to build practical cybersecurity skills while following responsible and ethical security practices.
