# Progress Checklist

- **Last updated:** 7 December 2026
- **Status key:** Not started · Planned · In progress · Blocked · Completed · Tested and documented

A task is only **Completed** once it has actually been done, and **Tested and documented** once it has been checked and written up in this repo. Reading or receiving instructions does not count.

## Can start now (no new hardware)

| # | Task | Machine | Status |
|---|---|---|---|
| 1 | Check laptop RAM and free disk (`free -h`, `df -h`) | Laptop (Arch) | Not started |
| 2 | Install QEMU/KVM, libvirt, virt-manager, dnsmasq | Laptop (Arch) | Planned |
| 3 | Enable libvirt and add user to `libvirt` group | Laptop (Arch) | Planned |
| 4 | Create `homelab-server-01` Ubuntu Server LTS VM | Laptop (Arch) | Planned |
| 5 | SSH key login to the VM | Laptop → VM | Not started |
| 6 | Linux admin practice (users, permissions, systemd, logs) | VM (Ubuntu) | Not started |
| 7 | UFW and SSH hardening | VM (Ubuntu) | Not started |
| 8 | Docker and Compose | VM (Ubuntu) | Not started |
| 9 | Uptime Kuma | VM (Ubuntu) | Not started |
| 10 | Prometheus, Node Exporter, Grafana | VM (Ubuntu) | Not started |
| 11 | Pi-hole (test only) | VM (Ubuntu) | Not started |
| 12 | Python server monitor | Laptop + VM | Not started |
| 13 | Windows Server + Active Directory | Laptop (VM) | Not started |
| 14 | `.gitignore` and noreply git email | Laptop | Not started |
| 15 | CV draft and internship tracker | — | Not started |

## Needs hardware

| Task | Waiting on | Status |
|---|---|---|
| SMART tests on all 4 drives | Drives | Blocked |
| Storage layout (RAID/ZFS) decision | Drives, NAS model | Blocked |
| Pool, datasets, SMB/NFS shares | Drives, NAS/server | Blocked |
| Disk failure and rebuild test | Pool | Blocked |
| Jellyfin with hardware transcoding | Server with Quick Sync | Blocked |
| Proxmox VE | Compute server | Blocked |
| VLANs | Managed switch / router support | Blocked |

## Services

| Service | Installed | Configured | Tested | Documented |
|---|---|---|---|---|
| QEMU/KVM + virt-manager | No | No | No | Plan only |
| Ubuntu Server VM | No | No | No | Plan only |
| Docker / Compose | No | No | No | No |
| Uptime Kuma | No | No | No | No |
| Prometheus / Grafana | No | No | No | No |
| Pi-hole | No | No | No | No |
| Jellyfin | No | No | No | No |

## Problems and solutions

| Date | Problem | Cause | Fix | Status |
|---|---|---|---|---|
| — | None yet | | | |

## Skills log

Add a skill only when it has been used hands-on.

| Skill | Evidence (repo link) | Date |
|---|---|---|
| — | | |

## Documentation

| Item | Status |
|---|---|
| README with objectives and hardware table | Completed |
| Day 1 virtual homelab plan (`2026-12-06-virtual-homelab.md`) | Completed (plan only; install not confirmed) |
| Roadmap, inventory, checklist | In progress |
| Network diagram | Not started |

## CV achievements

Write a bullet only after the work is done and tested. Example of the format, **not yet true**:

> *Built a virtual Linux lab with KVM on Arch Linux; deployed Docker-based monitoring (Prometheus, Grafana, Uptime Kuma) and documented setup and troubleshooting on GitHub.*

| Bullet | Backed by | Status |
|---|---|---|
| — | | |

## Internship applications

| Employer | Role | Location | Link | Applied | Status |
|---|---|---|---|---|---|
| — | | | | | |
