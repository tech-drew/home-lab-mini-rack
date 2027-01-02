# Home Lab

This is my home lab, built to learn infrastructure by running it. It started as a [prototype in a Lego rack](v1-lego-infrastructure-prototype/README.md) and is being rebuilt as v2.

## Current state

As of January 2, 2027, the lab is at v1.2: an OPNsense firewall handles routing, security and DNS, and the MikroTik RB5009 is now a switch and Wi-Fi controller. Firewall and intrusion prevention logs now go to Loki, with a Grafana dashboard. I am working on v1.3, where one server (infra01) is online and will replace my four-node thin client cluster, but no services have moved yet.

![My home lab: a Lego rack with the firewall, switch and four Wyse nodes, with infra01 on top of two HP EliteDesks and a UPS on the right](v1-to-v2-migration/images/infra01-on-elitedesks.jpg)

The lab on December 28, 2026.

## Versions

| Version | Milestone | Status |
|---|---|---|
| v1.0 | Lego rack prototype | Done |
| v1.1 | RB5009 firewall cleanup | Done 2026-12-13 |
| v1.2 | OPNsense cutover | Done 2026-12-27, remaining tests passed 2026-12-28 |
| v1.3 | infra01 replaces the Wyse cluster | In progress |
| v1.4 | CRS309 10G switch | Planned, switch not bought |
| v1.5 | Backups and TrueNAS on 10G | Planned |
| v2.0 | Talos Kubernetes cluster, Terraform for the firewall and switches | Planned |

## Goals

v2 focuses on Kubernetes and automation. My long-term goal is to learn the skills for platform engineering so I can eventually build an Internal Developer Platform in this home lab.

> [!IMPORTANT]
> ## These goals are subject to change
>
> AI is changing this field quickly, so I expect these goals to change as I learn.

## What this project shows

- **Network design:** VLAN segmentation with default deny between VLANs
- **Firewalls:** auditing a router config against my design, then moving to OPNsense with intrusion prevention
- **Migration:** building on the bench first, then cutting over and testing
- **Troubleshooting:** spanning tree, SFP link speed, DHCP, DNS and certificate renewal problems
- **Virtualization and storage:** Proxmox VE, TrueNAS, Proxmox Backup Server, iSCSI, SMB
- **Monitoring:** centralized logging with Loki and Grafana, a firewall dashboard, Uptime Kuma with Telegram alerts

## How I used AI

I created the high-level design and had monitored AI sessions (Claude) do the legwork.

## Known limitations

- This is a home lab.
- TrueNAS storage is mirrored but not backed up. A mirror protects against a failed drive, not against deletion, fire or theft.
- I have no off-site backup, so the lab does not meet the 3-2-1 rule.
- There is one firewall with no spare.

## Domains

`tech-drew.net` is for everything inside my LAN; `tech-drew.com` is kept for anything internet-facing and is currently unused.

## Documents

| Document | What it covers |
|---|---|
| [Project evolution](PROJECT-EVOLUTION.md) | The story from v1 to today, and why the design changed |
| [Changelog](CHANGELOG.md) | What changed and when |
| [Home Lab v1](v1-lego-infrastructure-prototype/README.md) | The Lego rack prototype |
| [Migration overview](v1-to-v2-migration/README.md) | The steps from v1 to v2 |
| [v1.1 firewall cleanup](v1-to-v2-migration/v1.1-rb5009-firewall-cleanup.md) | Closing the gaps on the RB5009 |
| [v1.2 OPNsense cutover](v1-to-v2-migration/v1.2-opnsense-cutover.md) | The new firewall and its test results |
| [v1.3 infra01](v1-to-v2-migration/v1.3-infra01.md) | Replacing the Wyse cluster |
| [Lessons learned](v1-to-v2-migration/lessons-learned.md) | Problems I hit and what fixed them |
| [Home Lab v2](v2-automated-infrastructure-foundation/README.md) | The OPNsense + MikroTik Design (December 2026) |
| [Network design](v2-automated-infrastructure-foundation/docs/networking/network-design.md) | VLANs and network layout |
| [Design history](v2-automated-infrastructure-foundation/docs/design-history/README.md) | Earlier designs |
| [MikroTik-Only Design (August 2026)](v2-automated-infrastructure-foundation/docs/design-history/2026-08-mikrotik-only-design.md) | Never built as v2 |
| [Firewalla + UniFi Design (November 2026)](v2-automated-infrastructure-foundation/docs/design-history/2026-11-firewalla-unifi-design.md) | Never built |
