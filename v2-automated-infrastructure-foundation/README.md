# Version 2: Automated Infrastructure Foundation

v2 follows the OPNsense + MikroTik Design (December 2026): a dedicated OPNsense firewall, MikroTik switching and, later, a three-node Talos Kubernetes cluster. I'm building it in steps from v1. The lab is at **v1.2** and I'm working on **v1.3**. v2.0 is not done.

## Goals

v2 focuses on Kubernetes and automation. My current goal is platform engineering. Long term, I want to learn the skills for it so I can eventually build an Internal Developer Platform in this home lab.

> [!IMPORTANT]
> ## These goals are subject to change
>
> AI is eliminating a lot of the jobs in this field, and I may need to pivot in the future. If that happens, this design will change with it.

## Why v2

v1 was always meant to be a prototype: you don't know what you don't know. It showed me three gaps:

1. 1G networking. 10G would be a big help inside the LAN.
2. No dedicated firewall and little security visibility.
3. The Wyse CPUs (Intel J5005) were a limit for some workloads.

## What changed from the original idea

I first described v2 as a six-node Proxmox cluster and a foundation for an Internal Developer Platform. Here is what changed:

| Original idea | Now |
|---|---|
| Six-node Proxmox cluster | Three bare-metal Talos nodes that can be wiped and rebuilt |
| Internal Developer Platform as part of v2 | A long-term goal, after v2.0 |
| Terraform and Ansible for everything | Terraform for the firewall and switches in v2.0. Ansible for automated updates is a future improvement |
| Waiting on funding for new equipment | Mostly hardware I already own, built in steps |

The [design history](docs/design-history/README.md) explains why the network and cluster changed.

## Why Talos

I chose Talos based on what I know today and what I want to learn. It is managed entirely through configuration files, which fits my focus on Kubernetes and automation. I may change my mind as I learn more, as I did with the earlier designs.

## Path to v2.0

| Version | Milestone | Status |
|---|---|---|
| v1.0 | Lego rack prototype | Done |
| v1.1 | RB5009 firewall cleanup | Done 2026-12-13 |
| v1.2 | OPNsense cutover | Done 2026-12-27, remaining tests passed 2026-12-28 |
| v1.3 | infra01 replaces the Wyse cluster | In progress. infra01 online 2026-12-28, no services moved yet |
| v1.4 | CRS309 10G switch | Planned. Switch not bought |
| v1.5 | Backups and TrueNAS on 10G | Planned |
| v2.0 | Talos Kubernetes cluster, Terraform for the firewall and switches | Planned |

## Documentation

- [Network design](docs/networking/network-design.md): the v2.0 target, with what is live today
- [Design history](docs/design-history/README.md): the two designs I didn't build
- [v1 to v2 migration](../v1-to-v2-migration/README.md): each step, test results and lessons
- [Vaultwarden organization schema](docs/vaultwarden/org-schema.md)
- [Vaultwarden naming schema](docs/vaultwarden/naming-schema.md)
- [DNS and reverse proxy](docs/networking/dns-and-reverse-proxy.md): describes the v1 Technitium setup
