# Changelog

Completed versions and design milestones, newest first. Planned work is in the [migration overview](v1-to-v2-migration/README.md).

## 2027-01-02: v1.2 follow-up (visibility and Wi-Fi)

- Sent [firewall and Suricata logs to Loki](v1-to-v2-migration/v1.2-opnsense-cutover.md#follow-up-january-2027) and built a Grafana dashboard for them.
- Redirected outside DNS lookups to fw01 and blocked DNS over TLS, so devices can't easily skip the ad blocker.
- Put both Wi-Fi bands under one name, with steering toward 5 GHz.
- Found that the firewall was blocking Proxmox certificate renewals. Allowed only what renewal needs.

## 2026-12-28: v1.3 started (infra01)

- Installed Proxmox VE 9.3.1 on [infra01](v1-to-v2-migration/v1.3-infra01.md) and brought it online. No services moved yet.
- Moved this step ahead of the 10G switch because it needs no purchase and retires devices sooner.

## 2026-12-27: v1.2 OPNsense cutover

- Moved routing, firewall, DHCP and DNS to [OPNsense on fw01](v1-to-v2-migration/v1.2-opnsense-cutover.md), and added Suricata intrusion prevention and ntopng.
- Changed the RB5009 to a Layer 2 switch and Wi-Fi controller.
- Linked fw01 and the RB5009 at 10G.
- Passed the remaining tests on 2026-12-28, including Guest and IoT isolation and recovery from a power cut.

## 2026-12-13: v1.1 RB5009 firewall cleanup

- Added [default deny](v1-to-v2-migration/v1.1-rb5009-firewall-cleanup.md) between VLANs and to the router.
- Limited router admin to Trusted and Management, and turned off Telnet, FTP and API.
- Corrected VLANs 70 and 98, and sent router logs to the log collector.
- Removed the 440 Mbps limit on the TrueNAS and Proxmox Backup Server ports.

## 2026-12-10: OPNsense + MikroTik Design (December 2026)

- Designed the actual [v2](v2-automated-infrastructure-foundation/README.md), now being built.
- Dropped Firewalla and UniFi because of cost, and because AI assistance made complexity less of a concern.
- Changed the planned cluster to bare-metal Talos nodes, with supporting services on infra01.
- Revised on 2026-12-26 (three cluster nodes) and 2026-12-28 (infra01 before the 10G switch).

## 2026-11-14: Firewalla + UniFi Design (November 2026)

- Published the [design](v2-automated-infrastructure-foundation/docs/design-history/2026-11-firewalla-unifi-design.md): Firewalla VM, UniFi networking and a six-node Proxmox cluster for Kubernetes.
- Aimed for simpler networking so I could focus on Kubernetes and automation.
- Revised on 2026-11-17. Never built.

## 2026-08-31: MikroTik-Only Design (August 2026)

- Published the [design](v2-automated-infrastructure-foundation/docs/design-history/2026-08-mikrotik-only-design.md): the v1 network plus Staging (70) and out-of-band (98) VLANs.
- Never built as v2.

## 2025-11-22: Home Lab v1 started

- Started the repo for [Home Lab v1](v1-lego-infrastructure-prototype/README.md), the Lego rack prototype (v1.0).
- Over the following months it grew into a MikroTik router and access point, a four-node Proxmox cluster, TrueNAS and Proxmox Backup Server.
