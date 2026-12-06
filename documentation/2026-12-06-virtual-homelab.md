# Homelab Journey — Day 1

- **Date** 06/12/2026
- **Topic** Virtualisation and Homelab Preparation
- **Status** In Progress

## Introduction

While waiting for my physical homelab equipment to arrive, I decided to begin developing my server administration and networking skills through virtualisation.

As I currently use CachyOS, an Arch-based Linux distribution, I will be using my existing laptop to create a virtual environment where I can experiment with different operating systems, services and networking configurations without affecting my main operating system.

## Objectives

- Set up a virtualisation environment.
- Create my first Linux server.
- Develop Linux server administration skills.
- Learn how to deploy and manage self-hosted services.
- Prepare for the arrival of my physical homelab equipment.
- Document my progress and any issues I encounter.

## Current Equipment

| Component | Specification |
|---|---|
| Laptop | Lenovo ThinkPad T14s Gen 3 AMD |
| Operating System | CachyOS |
| Desktop Environment | KDE Plasma |
| Virtualisation | QEMU/KVM |
| Virtual Machine Manager | Virt-Manager |

## Virtualisation Setup

I will be using QEMU, KVM and Virt-Manager to create and manage virtual machines on my laptop.

I will use the following command to install the required packages.

```bash
sudo pacman -Syu --needed qemu-desktop libvirt virt-manager dnsmasq
```

I will then configure the virtualisation environment and create an Ubuntu Server virtual machine.

## Virtual Machine Configuration

| Setting | Configuration |
|---|---|
| Hostname | homelab-server-01 |
| Operating System | Ubuntu Server LTS |
| Memory | 4GB |
| CPU | 2 virtual cores |
| Storage | 30GB |
| Networking | NAT |

This virtual machine will act as my first test server, allowing me to experiment with different services and configurations before implementing them on physical hardware.

## Planned Services and Technologies

### Linux Server Administration

I aim to improve my understanding of Linux through practical experience with SSH, user management, file permissions, system services, package management and system logs.

### Docker and Docker Compose

I will learn how containerisation works and how to deploy, configure and maintain applications using Docker and Docker Compose.

### Uptime Kuma

I plan to implement Uptime Kuma to monitor the availability of my services and configure notifications when services become unavailable.

### Pi-hole

I will use Pi-hole in a test environment to develop my understanding of DNS, network filtering and DNS troubleshooting.

### Grafana and Prometheus

I plan to create monitoring dashboards that display information about CPU usage, memory usage, storage and network performance.

### Windows Server and Active Directory

I will eventually create a separate Windows Server virtual machine in an isolated virtual network to gain experience with Active Directory, domain controllers, Group Policy and user account management.

## Progress Checklist

- [ ] Install QEMU and KVM
- [ ] Configure Virt-Manager
- [ ] Create Ubuntu Server virtual machine
- [ ] Configure SSH access
- [ ] Practise Linux server administration
- [ ] Install Docker and Docker Compose
- [ ] Deploy Uptime Kuma
- [ ] Deploy Pi-hole
- [ ] Configure Prometheus
- [ ] Create Grafana dashboard
- [ ] Create Windows Server virtual machine
- [ ] Configure Active Directory
- [ ] Document configurations and troubleshooting

## Challenges and Troubleshooting

This section will be updated as I encounter technical issues throughout the setup process. I will document the causes of these issues, the steps taken to investigate them and their solutions.

## Learning Outcomes

By completing this stage of my homelab project, I hope to develop a stronger understanding of virtualisation, server administration, networking, containerisation and infrastructure monitoring.

These skills will also help me apply the theoretical knowledge I have gained through my college coursework to practical scenarios.

## Reflection

While my physical equipment is on its way, I’m making use of the hardware I already have. Creating a virtual homelab gives me an opportunity to experiment, make mistakes and learn how to troubleshoot problems in a controlled environment.

This marks the beginning of my homelab journey, which I intend to continue developing alongside my college studies.
