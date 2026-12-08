# Homelab Roadmap: December 2026 to Summer 2027

- **Last updated:** 7 December 2026
- **Goal:** a working, documented homelab that supports applications for summer 2027 internships in Ireland (Tralee, Kerry, Munster and Dublin).
- **Status key:** Not started · Planned · In progress · Blocked · Completed · Tested and documented

> **Where things stand:** nothing is completed yet. The four 4TB drives and the NAS have not arrived, so their condition and the NAS model are unknown. No server has been bought. All dates below are targets, not commitments, and they shift when coursework or exams need the time.

## Guiding rules

1. **Apply while building.** Many summer internships recruit between autumn and early spring, so applications start in December, not after the lab is "finished".
2. **Fundamentals first.** Linux, networking and Docker come before Kubernetes, Wazuh or Active Directory.
3. **Every stage ends with evidence:** a journal entry, a config or script in the repo, a screenshot and one honest CV bullet.
4. **No hardware is needed for Phases 0 to 3.** Everything there runs on the ThinkPad in virtual machines.
5. **Nothing sensitive is published:** no passwords, tokens, private keys, public IP addresses or MAC addresses.

## Priorities (highest value to employers first)

| Priority | Area | Why employers care | Hardware needed? |
|---|---|---|---|
| 1 | Linux administration (SSH, users, permissions, systemd, logs) | Used in almost every IT support, sysadmin, cloud and DevOps role | No (VM) |
| 2 | Networking (IP, DNS, DHCP, firewalls, troubleshooting) | Core of support and infrastructure interviews | No (VM) |
| 3 | Git, GitHub and documentation | Shows you can work like a team member and explain your work | No |
| 4 | Docker and Docker Compose | Common in DevOps, cloud and software roles | No (VM) |
| 5 | Python automation (server monitor, backup manager) | Shows you can automate real admin tasks | No |
| 6 | Monitoring (Uptime Kuma, Prometheus, Grafana) | Shows you think about reliability, not just setup | No (VM) |
| 7 | Storage, RAID/ZFS and 3-2-1 backups | Shows you protect data and can recover from failure | Drives + NAS or server |
| 8 | Windows Server and Active Directory | Very common in Irish IT support and sysadmin jobs | No (VM, but RAM-hungry) |
| 9 | Security basics (SSH hardening, firewall policy, updates) | Asked about in nearly every infrastructure interview | No |
| 10 | CI/CD, Ansible, FastAPI/PostgreSQL | Stretch goals for DevOps and software roles | No |
| Later | Proxmox, Wazuh, VLANs, K3s | Useful but only after the basics are solid | Server, managed switch for VLANs |

## Timeline

Assumptions (please correct any that are wrong):
- Tesco work ends 22 December 2026, so the Christmas break is the biggest block of free time. *(Guess: about 23 December to mid-January.)*
- Semester 2 runs roughly late January to April, with exams around May. *(Guess: check your college calendar.)*
- About 5 to 8 hours a week during term, more during breaks. *(Guess.)*

### Phase 0: Foundations and applications (7 to 22 December 2026)
Low time while still working at Tesco, so keep it small.

| Task | Status |
|---|---|
| Confirm laptop RAM (16GB or 32GB?) and free disk space, because this decides how many VMs can run at once | Not started |
| Install QEMU/KVM, libvirt, virt-manager on the laptop (Arch) and confirm `virsh list --all` works | Planned |
| Create VM `homelab-server-01` (Ubuntu Server LTS, 2 vCPU, 4GB RAM, 30GB, NAT) | Planned |
| SSH into the VM from the laptop with a key, not a password | Planned |
| Add `.gitignore`, switch git author email to the GitHub noreply address | Not started |
| Draft a one-page CV with a "Homelab project (in progress)" section | Not started |
| Make an internship tracker and check which listed employers have live vacancies | Not started |
| Record drive and NAS arrival, condition and NAS model when they come | Blocked (waiting for delivery) |

### Phase 1: Linux core (23 December 2026 to mid-January 2027)
The biggest learning block. Christmas break.

| Task | Status |
|---|---|
| Users, groups, `sudo`, file permissions and ownership | Not started |
| Packages with `apt`, services with `systemctl`, logs with `journalctl` | Not started |
| Static IP with Netplan inside the VM's network | Not started |
| UFW firewall on the VM: allow SSH only, then add rules per service | Not started |
| SSH hardening: keys only, no root login | Not started |
| First Bash scripts (disk usage report, update script) | Not started |
| Snapshot the VM before changes and practise restoring it | Not started |
| Journal entries for each day worked, including what broke | Not started |
| **Apply to at least 5 internships** | Not started |

### Phase 2: Docker and monitoring (mid-January to end of February 2027)

| Task | Status |
|---|---|
| Install Docker Engine and Compose plugin on the VM (official Docker docs) | Not started |
| Learn images, containers, volumes, networks and environment variables on the CLI | Not started |
| Deploy Uptime Kuma with Compose, monitor the VM's SSH and web services | Not started |
| Deploy Prometheus, Node Exporter and Grafana; build one dashboard | Not started |
| Practise updating a container and backing up its volume | Not started |
| Portainer, only after the CLI is comfortable | Not started |
| Commit Compose files to `docker/` and `monitoring/` (no secrets: use `.env` files that are git-ignored) | Not started |

### Phase 3: Python portfolio project 1 and networking (March 2027)

| Task | Status |
|---|---|
| Python server monitor: CPU, RAM, disk, service status, log file, simple alert | Not started |
| README for the script, explaining design decisions in your own words | Not started |
| Pi-hole in a VM or container; point a test VM at it for DNS | Not started |
| SMB share from the Ubuntu VM, mounted from the laptop | Not started |
| Draw a simple network diagram of the virtual lab in `diagrams/` | Not started |
| Optional: Cisco CCST Networking or AZ-900 study, only if free time allows | Not started |

### Phase 4: Physical hardware and storage (from arrival; target March to April 2027)
Depends on the drives and NAS arriving and on the server decision.

| Task | Status |
|---|---|
| Record each drive's model and serial, run SMART short and long tests | Blocked (waiting for drives) |
| Decide final layout (separate NAS + compute, or all-in-one) | Blocked (waiting for NAS model) |
| Decide RAID/ZFS layout and write down why (see storage notes below) | Not started |
| Create pool and datasets, SMB/NFS shares, permissions | Blocked |
| Simulate a disk failure and rebuild; document the recovery | Blocked |
| Set up a 3-2-1 backup plan for important data | Not started |
| Jellyfin with direct play first; test hardware transcoding later | Blocked |

### Phase 5: Exams and light maintenance (May 2027)
Exams come first. Keep the lab running and do small things only.

| Task | Status |
|---|---|
| Patch and update everything once | Not started |
| Tidy README, add screenshots, update CV bullets | Not started |
| Prepare interview answers for 3 projects (what, why, what broke, what I learned) | Not started |

### Phase 6: Stretch goals (June 2027 onward, or during the internship)

| Task | Status |
|---|---|
| Windows Server VM with Active Directory, a domain-joined client and one Group Policy | Not started |
| Backup manager script (timestamps, checksums, retention, logs) | Not started |
| GitHub Actions to lint Python and validate Compose files | Not started |
| Ansible playbook to set up a fresh Ubuntu server | Not started |
| FastAPI + PostgreSQL REST API in Docker, deployed to the lab | Not started |
| Proxmox VE on the compute server, if hardware allows | Not started |
| Secure remote access (WireGuard or Tailscale; no open ports) | Not started |
| Wazuh, VLANs, K3s | Not started |

> **Windows Server note:** a domain controller plus a client VM needs several GB of RAM on top of the Ubuntu VM. If the laptop has 16GB, run Windows labs on their own, not alongside the Linux stack. *(Estimate.)*

## Storage notes (for when the drives arrive)

With 4 × 4TB drives (16TB raw), before filesystem overhead:

| Layout | Usable (approx.) | Drives that can fail | Notes |
|---|---|---|---|
| RAID 5 / RAIDZ1 | ~12TB | 1 | Long rebuilds on 4TB disks put strain on the others |
| RAID 6 / RAIDZ2 | ~8TB | Any 2 | Safest for 4 disks, slower writes |
| RAID 10 / ZFS mirrors | ~8TB | 1 per mirror pair | Fast rebuilds, easier to expand in pairs |

**RAID is not a backup.** It keeps the system running through a disk failure; it does not protect against deletion, ransomware, fire or theft. The decision depends on the drives' age and SMART health, so wait until they have been tested.

## Internship applications

Apply continuously from December. Targets to research (vacancies **not verified**): Aspen Grove Solutions, Fexco, Dairymaster, ViClarity, SMBC/JRI, Nostra. Also check gradireland, LinkedIn Jobs, IrishJobs and your college careers office.

| Milestone | Target date | Status |
|---|---|---|
| CV draft with homelab section | 22 December 2026 | Not started |
| Tracker created, live vacancies checked | 22 December 2026 | Not started |
| First 5 applications sent | 15 January 2027 | Not started |
| 15 applications sent | 28 February 2027 | Not started |
| Mock interview (careers office) | March 2027 | Not started |

## Documentation habit

After each milestone, add to the repo:
1. A dated journal entry in `documentation/` (what, why, commands, what broke, fix).
2. Configs or scripts in the matching folder, with secrets removed.
3. Screenshots in `screenshots/<date>/`, with IPs and hostnames blurred if needed.
4. One CV bullet in [progress-checklist.md](progress-checklist.md), written only once the work is done and tested.
