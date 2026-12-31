
# Homelab

A personal learning environment for developing practical skills in Linux, Windows administration, virtualization, networking, automation, and cybersecurity.

This repository documents my hands-on technical projects, lab exercises, system configurations, and continued development as I transition into professional IT.

## Purpose

I use my homelab to connect technical concepts with practical experience through experimentation, configuration, testing, and documentation.

My learning objectives include:

- Linux and Windows system administration.
- Windows Server and Active Directory.
- Virtualization and virtual networking.
- Network configuration and troubleshooting.
- Security testing in controlled environments.
- Remote system administration.
- Bash scripting and automation.
- Technical documentation.

## Environment Status

**The homelab is currently undergoing a hardware and infrastructure transition.**

My current computing environment consists of a mini PC running Ubuntu.

Previous lab environments were built using dedicated desktop hardware and several virtualization platforms. Following a recent hardware transition, I am reevaluating my lab architecture and will document the new environment as it develops.

The projects and writeups in this repository represent work completed across multiple iterations of my homelab.

## Previous Lab Environments

### Linux — QEMU/KVM and libvirt

My earlier Linux-based homelab used QEMU/KVM and libvirt to create and manage virtual machines.

This environment supported my initial cybersecurity exercises, including network reconnaissance, service enumeration, API interaction, and controlled exploitation of intentionally vulnerable systems.

The security writeups in this repository were completed using this environment.

### Windows — VMware Workstation Pro

A later iteration of my homelab used VMware Workstation Pro on a Windows 11 IoT Enterprise LTSC host.

#### Host Hardware

| Component | Specification |
|-----------|---------------|
| CPU | AMD Ryzen 9 9900X |
| RAM | 64 GB DDR5 |
| GPU | Sapphire Pulse Radeon RX 9070 XT 16 GB |
| Storage | Dedicated 1 TB NVMe drive for virtual machines and ISO images |
| Hypervisor | VMware Workstation Pro |

#### Virtual Machines

| Operating System | Purpose |
|------------------|---------|
| Kali Linux | Security testing and networking exercises |
| Metasploitable 2 | Intentionally vulnerable lab target |
| Windows Server 2022 | Windows Server and Active Directory learning |
| Windows 11 Pro | Windows client administration |
| Ubuntu 26.04 | Software and configuration testing |

The virtual machines used VMware Workstation's default NAT networking.

Dedicated network segmentation was planned but had not been implemented before this environment was retired.

### Proxmox VE

I also completed an introductory Proxmox VE deployment on dedicated mini-PC hardware.

This included:

- Installing Proxmox VE on physical hardware.
- Provisioning a virtual machine.
- Recovering administrative access to my residential mesh router.
- Restoring existing wireless network settings to minimize disruption to household users.
- Configuring DHCP reservations for lab systems.
- Preparing a virtual machine for SSH-based remote administration practice.

This was an initial exploration of Proxmox rather than a permanent virtualization deployment.

The mini PC has since been repurposed as my Ubuntu workstation.

## Windows Server and Active Directory

In my previous VMware environment, I installed and updated Windows Server 2022 and Windows 11 Pro virtual machines in preparation for building an Active Directory lab.

The domain environment had not yet been implemented before the hardware transition.

Future learning objectives include:

- Configuring a Windows Server domain controller.
- Joining Windows clients to a domain.
- Managing users, groups, and organizational units.
- Understanding and configuring Group Policy.
- Exploring DNS and its relationship to Active Directory.
- Practicing Windows system administration and troubleshooting.

## Security Lab Experience

My security lab exercises have focused on understanding networking, exposed services, application behavior, and introductory vulnerability exploitation.

Tools used during these exercises include:

- Kali Linux
- Nmap
- curl
- Metasploit
- Metasploitable 2

These exercises were conducted in personal or intentionally vulnerable environments for educational purposes.

## Selected Writeups

### Home Network Security Assessment

An authorized assessment of my personal home network using network discovery, service enumeration, and device identification techniques.

The assessment documents observed network services, potential security concerns, and recommendations for improving network security.

[Read the writeup](writeups/home-network-assessment.md)

### Roku API Reconnaissance

An exploration of the Roku External Control Protocol using Nmap and curl.

The exercise involved device discovery, HTTP requests, XML response interpretation, application enumeration, and verification of device control functionality.

[Read the writeup](writeups/roku-api-reconnaissance.md)

### vsftpd 2.3.4 Backdoor on Metasploitable 2

An introductory exploitation exercise against the intentionally vulnerable Metasploitable 2 virtual machine using Nmap and Metasploit.

This exercise provided practical exposure to service enumeration, known vulnerabilities, exploitation, privilege verification, and remediation concepts.

[Read the writeup](writeups/vsftpd-exploit-writeup.md)

## Repository Structure

    homelab/
    ├── setup/          # Environment setup and configuration documentation
    ├── writeups/       # Lab exercises and technical writeups
    ├── scripts/        # Automation and helper scripts
    └── README.md

## Current Learning Areas

- Linux system administration.
- Windows Server and Active Directory.
- Virtualization and infrastructure services.
- Networking and network segmentation.
- SSH and remote system administration.
- Bash scripting and automation.
- Git and collaborative development workflows.
- Cybersecurity fundamentals.

## Planned Work

As my computing environment evolves, I intend to continue developing the homelab through:

- Establishing a sustainable virtualization environment.
- Building a Windows Server and Active Directory lab.
- Implementing appropriate network segmentation.
- Expanding remote administration experience.
- Developing and documenting automation projects.
- Continuing practical networking and security exercises.

## Responsible Use

Security testing documented in this repository is performed only on systems I own, intentionally vulnerable lab targets, or systems for which I have explicit authorization.

Intentionally vulnerable systems should be isolated from trusted networks and should not be exposed to the public internet.

## Project Philosophy

This repository is a record of my technical development rather than a finished infrastructure project.

My objective is to understand the technologies I work with, develop practical skills, document what I learn, and gradually become more independent in configuring, maintaining, and troubleshooting systems.
