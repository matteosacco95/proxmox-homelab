# Proxmox Homelab

Documentation for my Proxmox VE homelab: a self-hosted security monitoring, endpoint management, file sync, and media stack that doubles as a test bed for new VMs, operating systems, and tooling.

> **Status:** Active / continuously evolving. See [CHANGELOG.md](CHANGELOG.md) for recent changes.

## What's in the lab

| Service | Purpose | Doc |
|---|---|---|
| [Proxmox VE](https://www.proxmox.com/) | Hypervisor (VMs + LXC) | [docs/proxmox/](docs/proxmox/) |
| [Wazuh](https://wazuh.com/) | SIEM / XDR, file integrity, vulnerability detection | [docs/services/wazuh.md](docs/services/wazuh.md) |
| [FleetDM](https://fleetdm.com/) | osquery-based endpoint management and visibility | [docs/services/fleetdm.md](docs/services/fleetdm.md) |
| [Nextcloud](https://nextcloud.com/) | Self-hosted file sync, calendar, contacts | [docs/services/nextcloud.md](docs/services/nextcloud.md) |
| [Jellyfin](https://jellyfin.org/) | Media server | [docs/services/jellyfin.md](docs/services/jellyfin.md) |
| Test VMs | Rotating sandbox for new OSes and tools | [docs/lab/](docs/lab/) |

## Documentation map

**Start here**
- [Architecture overview](docs/architecture.md): diagrams and design decisions
- [Hardware](docs/hardware.md): host specs, storage layout
- [Network](docs/network.md): VLANs, IP plan, DNS, firewall, remote access
- [VM / CT inventory](docs/inventory.md): every guest, its ID, IP, and purpose

**Building and running**
- [Proxmox setup](docs/proxmox/setup.md)
- [VM template and cloud-init](docs/proxmox/vm-templates.md)
- [Services](docs/services/): one page per application

**Operations**
- [Backup and recovery](docs/operations/backup-and-recovery.md)
- [Updates and maintenance](docs/operations/maintenance.md)
- [Monitoring and alerting](docs/operations/monitoring.md)
- [Security hardening](docs/operations/security.md)
- [Troubleshooting](docs/operations/troubleshooting.md)

**Experimenting**
- [Lab workflow](docs/lab/workflow.md): how new VMs are spun up and torn down
- [Experiment log](docs/lab/experiment-log.md): running record of what I've tried
- [Ideas / roadmap](docs/lab/roadmap.md)

## Repository layout

```
.
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── docs/
│   ├── architecture.md
│   ├── hardware.md
│   ├── network.md
│   ├── inventory.md
│   ├── proxmox/        # host setup, templates
│   ├── services/       # per-application docs
│   ├── operations/     # backup, maintenance, security, troubleshooting
│   └── lab/            # experiment workflow, log, roadmap
├── templates/          # copy-paste templates for new docs
└── .github/            # issue templates
```

## Conventions

- Placeholders look like `<LIKE_THIS>` or `CHANGEME`. **Never commit real passwords, API keys, enrollment secrets, or public IPs.**
- Internal IPs use the documented scheme in [network.md](docs/network.md).
- Shell blocks starting with `#` run as root; `$` as a normal user.
- Every guest must have an entry in [inventory.md](docs/inventory.md).

## License

Documentation is released under the MIT License (add a `LICENSE` file when publishing).
