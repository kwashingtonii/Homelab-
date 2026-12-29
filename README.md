# Home Lab: Proxmox Virtualization, Docker Services, and Network Segmentation

A self-hosted home lab built on a single refurbished mini PC. It runs virtual machines and containerized services on Proxmox, with network-wide ad blocking, remote access, and media services. A firewall with VLAN segmentation is the next phase.

> **Status:** Phases 1-3 complete, Phase 4 in progress, Phase 5 planned. See the [roadmap](#roadmap).

![Rack photo](docs/images/rack.jpg)

## Goals

- Learn virtualization, containers, and networking hands-on
- Run useful services at home without monthly subscriptions
- Practice real troubleshooting and document the fixes
- Build toward a segmented network with a dedicated firewall (Guest, IoT, and Home VLANs)

## Architecture

```mermaid
flowchart TD
    I[Internet - AT&T fiber] --> G[AT&T BGW320 gateway]
    G --> S[TP-Link TL-SG108 switch]
    S --> P[HP EliteDesk 800 G3 Mini<br/>Proxmox VE]
    P --> V[Debian VM<br/>Docker Engine]
    V --> A[AdGuard Home]
    V --> PL[Plex]
    V --> J[Jellyfin]
    V --> PT[Portainer]
    P -.-> O[Orico 2-bay USB storage]
    T[Phone / laptop away from home] -. Tailscale .-> V
```

**Planned design:** AT&T gateway in passthrough mode, then an OPNsense firewall, then a managed switch, then a VLAN-capable access point serving Home, Guest, and IoT networks. See [docs/network-plan.md](docs/network-plan.md).

## Hardware

| Component | Details |
|---|---|
| Server | HP EliteDesk 800 G3 Mini, Intel i7-7700T, 16GB DDR4, 240GB NVMe SSD |
| Switch | TP-Link TL-SG108, 8-port gigabit (unmanaged) |
| Gateway | AT&T BGW320 fiber gateway |
| Storage | Orico 2-bay USB drive enclosure |
| Rack | TecMojo 10-inch desktop rack with shelves |

## Software Stack

| Layer | Software | Purpose |
|---|---|---|
| Hypervisor | Proxmox VE 9.x | Runs the virtual machines and containers |
| Guest OS | Debian (VM) | Host for all Docker workloads |
| Containers | Docker Engine, Portainer CE | Run and manage services |
| Services | AdGuard Home | Network-wide DNS ad and tracker blocking |
| Services | Plex / Jellyfin | Media streaming for my own library |
| Remote access | Tailscale | Private access from anywhere, no port forwarding |

## Screenshots


### 1. Proxmox VE — Virtualization

Proxmox VE serves as the foundation of my homelab, hosting virtual machines and LXC containers for my self-hosted infrastructure.

![Proxmox VE Dashboard](docs/images/proxmox-sanitized.webp)

### 2. Portainer — Container Management

Portainer CE provides a web-based interface for managing Docker containers, monitoring workloads, and deploying self-hosted applications.

![Portainer Container Dashboard](docs/images/portainer-sanitized.webp)

### 3. AdGuard Home — Network-Wide DNS Filtering

AdGuard Home provides network-wide DNS filtering to block advertisements and unwanted domains. The dashboard shows my initial testing results.

![AdGuard Home Dashboard](docs/images/adguardhome-sanitized.webp)
## What I Built

1. Installed Proxmox VE on bare metal, replacing Windows 10 on the mini PC.
2. Created a Debian VM with the QEMU guest agent so Proxmox can see its IP and shut it down cleanly.
3. Installed Docker Engine from Docker's official repository and deployed Portainer CE.
4. Deployed AdGuard Home with Docker Compose through a Portainer stack.
5. Deployed Plex and set up client access, including Roku.
6. Set up Tailscale for secure remote access.

## Troubleshooting Log

| Problem | Cause | Fix |
|---|---|---|
| Proxmox web UI timed out | The installer was given an address on the wrong subnet (172.16.x.x) instead of my home network (192.168.1.x) | Edited `/etc/network/interfaces`, `/etc/hosts`, and `/etc/resolv.conf` with `sed`, then rebooted |
| `docker.service` failed to start on the first VM | Service exited with an error on start | Read the unit logs with `systemctl status` and `journalctl`, then standardized on a Debian VM |
| Portainer showed "instance timed out" | Portainer locks setup after 5 minutes without an admin account | `docker restart portainer`, then created the admin account using the one-time setup token from `docker logs` |
| Portainer stack would not deploy | YAML indentation errors from the editor's auto-indent, plus a typo in the image name | Pasted clean YAML and corrected the image name |
| Roku could not authenticate to Plex | Server claim and client linking issues | Re-linked the account and checked Docker networking and DNS filtering |

## Security Practices

- No ports forwarded on the home router. Remote access goes through Tailscale only.
- Unique strong passwords, with 2FA enabled on my Plex and Tailscale accounts.
- Services run inside VMs and containers rather than on the hypervisor.
- Admin interfaces are reachable only from the local network or the Tailscale network.
- Secrets, tokens, and the router's access code are never committed to this repository.

## Roadmap

- [x] Proxmox VE installed and updated
- [x] Debian VM with Docker and Portainer
- [x] AdGuard Home deployed
- [x] Plex deployed
- [ ] Tailscale remote access verified from phone and laptop
- [ ] DHCP reservation for the server
- [ ] Jellyfin deployed
- [ ] Orico storage attached to the VM for media
- [ ] Automated Proxmox backups, plus a tested restore
- [ ] UPS with automatic shutdown (NUT)
- [ ] OPNsense firewall, managed switch, and VLAN-capable access point
- [ ] Separate Home, Guest, and IoT VLANs with firewall rules
- [ ] Monitoring with Uptime Kuma, then Grafana and Prometheus
- [ ] Immich for photo backup

## Skills Demonstrated

Virtualization (Proxmox, KVM) · Linux administration (Debian) · Docker and Docker Compose · DNS and ad blocking · IP addressing and subnetting · Remote access and VPN (Tailscale) · Troubleshooting with logs · Technical documentation · Backup and recovery planning · Network segmentation (planned)

## Lessons Learned

- Check the IP and subnet during the install, since the wrong network breaks access to everything.
- Read the logs first. `journalctl` and `docker logs` turn "it failed" into a fixable error.
- Keep stateful data in Docker volumes so containers can be rebuilt without losing it.
- Document as you go. The notes in this repo came from real mistakes.

## Repository Layout

```
.
├── README.md
├── docs/
│   ├── network-plan.md        # IP plan and VLAN design
│   ├── setup-notes.md         # Step-by-step build notes
│   └── images/                # Rack photo, diagrams, screenshots
└── stacks/
    ├── adguard.yml            # Docker Compose files (no secrets)
    ├── jellyfin.yml
    └── plex.yml
```
