# Project Evolution

This is my home lab. I built v1 as a prototype, drew up several designs for v2, and I am now moving to the one I chose. Today, January 2, 2027, the lab is at v1.2 and I am working on v1.3.

## Home Lab v1: the prototype

I started the repo on November 22, 2025. [Home Lab v1](v1-lego-infrastructure-prototype/README.md) was a MikroTik RB5009 router, a MikroTik cAP ax access point, four Dell Wyse 5070s (Intel J5005) in a Proxmox cluster, and two HP EliteDesk 800 G4 SFFs for TrueNAS and Proxmox Backup Server. The modem, router and Wyse nodes sat in a rack I built from Lego and Mega Bloks.

It was always meant to be a prototype. You don't know what you don't know. My goals were to:

- Get a basic VLAN design set up
- Run core services
- Learn about hypervisors
- Find my needs and gaps before spending significantly more money on v2

It taught me Proxmox clustering and high availability, network segmentation, iSCSI, SMB, centralized logging, monitoring and alerting, and backup and recovery.

## Gaps v1 exposed

- **Speed.** The LAN was 1G. 10G would be a huge help.
- **Firewall and visibility.** There was no dedicated firewall and little security visibility into systems. Firewall visibility was a known weakness.
- **CPU.** The J5005 limited some workloads.

Security concerns are largely why none of my services face the internet.

## MikroTik-Only Design (August 2026)

[This design](v2-automated-infrastructure-foundation/docs/design-history/2026-08-mikrotik-only-design.md), published August 31, 2026, kept the v1 network and added a Staging VLAN (70) and an out-of-band VLAN (98). It was never built as v2.

Before that, in June 2026, I had also [sketched putting a Firewalla in front of the RB5009](v1-lego-infrastructure-prototype/docs/networking/edge-security-design.md).

## Firewalla + UniFi Design (November 2026)

[This design](v2-automated-infrastructure-foundation/docs/design-history/2026-11-firewalla-unifi-design.md), published November 14, 2026 and revised November 17, 2026, used:

- Firewalla as a VM on a Proxmox edge host
- UniFi switches and access points
- A six-node Proxmox cluster running Kubernetes VMs

My complexity budget was a real concern. I wanted simpler networking so I could spend my effort on Kubernetes and automation. It was never built.

## OPNsense + MikroTik Design (December 2026)

This is the actual v2, designed December 10, 2026 and revised December 26 and 28, 2026. I dropped Firewalla and UniFi for two reasons:

- **Cost.** OPNsense is free, and I already owned the MikroTik gear and the Lenovo M90q machines. The November design needed new UniFi switches and access points and a Firewalla subscription.
- **AI advancements.** AI has reached the point where a good chunk of the complexity can be offloaded to it to assist with problem solving, so complexity mattered less.

The cluster changed too. Six Proxmox nodes running Kubernetes VMs became three bare-metal Talos nodes that I can wipe and rebuild, with supporting services kept outside the cluster on one server, infra01.

The November design offered two things my current one doesn't: Wi-Fi roaming across several access points, and a polished phone app. I have one access point, so roaming does not matter today.

See the [v2 overview](v2-automated-infrastructure-foundation/README.md) and [network design](v2-automated-infrastructure-foundation/docs/networking/network-design.md).

## The v1.x migration

I am [moving from v1 to v2 in steps](v1-to-v2-migration/README.md).

| Version | Milestone | Status |
|---|---|---|
| v1.1 | [RB5009 firewall cleanup](v1-to-v2-migration/v1.1-rb5009-firewall-cleanup.md) | Done 2026-12-13 |
| v1.2 | [OPNsense cutover](v1-to-v2-migration/v1.2-opnsense-cutover.md) | Done 2026-12-27, remaining tests passed 2026-12-28 |
| v1.3 | [infra01 replaces the Wyse cluster](v1-to-v2-migration/v1.3-infra01.md) | In progress |

**v1.1.** I compared the router's exported config with my own v1 design and found the router did not enforce what I had documented. For example, Guest and IoT could reach the Servers and Management VLANs. I added default deny between VLANs and to the router.

**v1.2.** A dedicated OPNsense firewall took over routing, firewall rules, DHCP, DNS and intrusion prevention. The RB5009 became a Layer 2 switch and Wi-Fi controller. In early January 2027 I [followed up](v1-to-v2-migration/v1.2-opnsense-cutover.md#follow-up-january-2027) with central firewall logs, a dashboard and a block on ways around my DNS.

**v1.3, where I am now.** infra01, a Lenovo M90q running Proxmox VE, came online December 28, 2026. No services have moved yet. I moved this step ahead of the 10G switch because it needs no purchase and retires devices sooner. The trade-off is losing Proxmox high availability: if infra01 fails, I will restore from Proxmox Backup Server.

## How I used AI

I created the high-level design and had monitored AI sessions (Claude) do the legwork.

## What's next

First I will finish v1.3: check the backups with a test restore, then move guests one at a time.

| Version | Plan |
|---|---|
| v1.4 | Add a MikroTik CRS309 10G switch (not bought yet) |
| v1.5 | Move backups and TrueNAS to 10G |
| v2.0 | Three M90q nodes running a Talos Kubernetes cluster, and Terraform for the firewall and switches |

Not tied to a version: 90 days of logs in Loki (30 today), clean shutdown from the UPSes, automated updates with Ansible, a backup for the TrueNAS file share, off-site backup, a second firewall, IPv6 and a proper 19-inch rack.

## Long-term goal

My current goal is platform engineering. I want to learn the skills for it so I can eventually build an Internal Developer Platform in this home lab. v2 is the groundwork, because it focuses on Kubernetes and automation.

> [!IMPORTANT]
> ## These goals are subject to change
>
> AI is eliminating a lot of the jobs in this field, and I may need to pivot in the future. If that happens, this design will change with it.
