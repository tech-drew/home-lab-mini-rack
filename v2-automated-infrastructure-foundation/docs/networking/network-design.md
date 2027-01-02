# v2 network design: OPNsense + MikroTik

This is the OPNsense + MikroTik Design (December 2026), the v2.0 target for my home lab. I designed it on December 10, 2026 and revised it on December 26 and 28. The live status was updated on January 2, 2027.

The lab is at v1.2 and I'm working on v1.3.

| Live today (2027-01-02) | Still planned |
|---|---|
| OPNsense firewall (fw01) doing all routing | CRS309 10G switch (not bought) |
| RB5009 as Layer 2 switch and Wi-Fi controller | Moving services to infra01 |
| 10G link from fw01 to the RB5009 | 10G for infra01, PBS and TrueNAS |
| infra01 installed, no services moved yet | Three-node Talos cluster and VLAN 5 (v2.0) |
| PBS, TrueNAS, Wyse cluster and access point on 1G | Terraform for the firewall and switches (v2.0) |

See the [migration notes](../../../v1-to-v2-migration/README.md) for how I'm getting there, and the [design history](../design-history/README.md) for the designs this replaced.

## Target topology

```mermaid
flowchart TB
    ISP(["ISP modem"])
    FW["fw01<br/>OPNsense"]
    CRS["CRS309<br/>10G switch"]
    RB["RB5009<br/>Layer 2 switch + CAPsMAN"]
    AP["cAP ax<br/>Wi-Fi"]
    INFRA["infra01<br/>Proxmox VE"]
    NAS["truenas01"]
    PBS["pbs01"]
    K8S["k8s01 to k8s03<br/>Talos Linux"]

    ISP -->|1G copper SFP| FW
    FW ==>|10G| CRS
    CRS ==>|10G| RB
    CRS ==>|10G| INFRA
    CRS ==>|10G| NAS
    CRS ==>|10G| PBS
    CRS ==>|10G| K8S
    RB -->|1G| AP
    RB -.->|1G, VLAN 5: PXE and AMT| K8S
    RB -.->|1G, VLAN 5: AMT| INFRA
```

Today there is no CRS309: fw01 links to the RB5009 by 10G DAC, and the rest uses 1G.

## Hardware roles

| Host | Hardware | Role | Status |
|---|---|---|---|
| fw01 | Lenovo M90q Tiny (i5-10500T, 32 GB), dual-port Mellanox ConnectX-4 Lx | Firewall, router and network services | Live |
| RB5009 | MikroTik RB5009 | Layer 2 switch, Wi-Fi controller (CAPsMAN) | Live |
| cAP ax | MikroTik cAP ax | Wi-Fi | Live |
| CRS309 | MikroTik CRS309-1G-8S+IN, eight 10G SFP+ ports | 10G switch | Planned (v1.4) |
| infra01 | Lenovo M90q (i5-10500T, 32 GB), Proxmox VE, single host | Supporting services, replaces the Wyse cluster | Online, empty (v1.3) |
| truenas01 | HP EliteDesk 800 G4 SFF | TrueNAS storage | Live at 1G, 10G at v1.5 |
| pbs01 | HP EliteDesk 800 G4 SFF | Proxmox Backup Server | Live at 1G, 10G at v1.5 |
| k8s01 to k8s03 | Three Lenovo M90q | Talos Kubernetes | Planned (v2.0) |

## The firewall

fw01 runs OPNsense 26.7 on bare metal, with ZFS on one drive. It handles:

- Routing, NAT and firewall rules
- DHCP (Kea)
- DNS with ad blocking (Unbound)
- Time
- Intrusion prevention (Suricata)
- Per-device traffic visibility (ntopng)
- Logs and Suricata alerts sent to Loki, with a Grafana dashboard

The RB5009 does no routing. Its old routing settings are disabled, not deleted, so I can go back. I have not tested that rollback.

## VLANs

| VLAN | Name | Subnet | Gateway | DHCP | Internet |
|---|---|---|---|---|---|
| 5 | Provision (added at v2.0) | 10.100.5.0/24 | fw01 | Reservations only | Installer downloads only |
| 10 | Servers | 10.100.10.0/24 | fw01 | No | Blocked by default |
| 20 | Trusted | 10.100.20.0/24 | fw01 | Yes | Yes |
| 30 | Guest | 10.100.30.0/24 | fw01 | Yes | Yes, internet only |
| 40 | IoT | 10.100.40.0/24 | fw01 | Yes | Yes, internet only |
| 50 | Backup | 10.100.50.0/24 | None, never routed | No | No |
| 60 | Storage | 10.100.60.0/24 | None, never routed | No | No |
| 70 | Staging | 10.100.70.0/24 | fw01 | Yes | Yes, internet only |
| 98 | Out-of-band | 10.100.98.0/24 | fw01 | Yes | No |
| 99 | Management | 10.100.99.0/24 | fw01 | No | Blocked by default |

- VLAN 5 will be used for PXE boot and Intel AMT.
- VLANs 50 and 60 use MTU 9000. All others use 1500.
- VLAN 1 is unused. VLAN 999 catches untagged frames on trunk ports.

## Routing and firewall principles

- **One router.** fw01 routes between VLANs. VLANs 50 and 60 have no gateway.
- **Default deny** between VLANs.
- **No inbound ports.** None of my services are internet-facing. Remote access goes through Tailscale.
- **Trusted can reach every other routed network.**
- **Guest, IoT and Staging get internet only.**
- **Servers and Management have internet blocked by default.**
- **Suricata inspects internet-bound traffic** from every VLAN that has internet, and blocks. If it stops, internet traffic stops too (it fails closed).

Today the rules are set up through the OPNsense web interface with imported rule files. Moving the firewall and switch configuration to Terraform is part of v2.0.

## DNS and domains

fw01 answers all internal names. On Trusted, Guest, IoT and Staging, lookups to outside DNS servers are redirected to fw01 and DNS over TLS is blocked. Technitium, the v1 DNS server, is stopped and will be removed. The [v1 DNS and reverse proxy guide](dns-and-reverse-proxy.md) describes the old setup.

| Domain | Use |
|---|---|
| `tech-drew.net` | Everything inside the LAN |
| `tech-drew.com` | Kept for anything internet-facing. Currently unused. |

Certificates come from Let's Encrypt through DNS checks, so nothing is exposed to the internet.

## Storage and backup

- TrueNAS holds the file share. At v2.0 it will also hold cluster data over NFS.
- VMs and containers back up to Proxmox Backup Server.
- infra01 will keep its VMs on its own NVMe drive, so services keep running when TrueNAS is down.

**What is not covered:** TrueNAS storage is mirrored but not backed up. A mirror protects against a failed drive, not against deletion, fire or theft. I have no off-site backup, so the lab does not meet the 3-2-1 rule. I'm considering both for a future design change.

## The cluster (planned, v2.0)

- Three M90q nodes running Talos Linux on bare metal.
- All three are control plane and also run apps.
- Network boot (PXE) for rebuilds, configuration in Git, data on TrueNAS over NFS.
- Supporting services stay outside the cluster, on infra01.

I chose Talos based on what I know today and what I want to learn. It is managed entirely through configuration files, which fits my focus on Kubernetes and automation. I may change my mind as I learn more, as I did with the earlier designs.

v2.0 is done when I can wipe one node and rebuild it without losing data, and the firewall and switch configuration is in Terraform.

## Known limitations

- One firewall and one access point.
- Traffic between VLANs is not inspected by Suricata.
- Moving to infra01 will end Proxmox high availability. If infra01 fails, I will restore from Proxmox Backup Server.
- RAM is the limit on infra01: every guest must fit in 32 GB.
- infra01's onboard Intel I219-LM is the same type that hangs under load in the EliteDesks. I still need to apply the [TSO/GSO fix](../../../v1-lego-infrastructure-prototype/docs/storage/intel-i219-hardware-hang.md).

Future improvements, not tied to a version:

- 90 days of logs in Loki (30 today)
- Clean shutdown from the UPSes
- Automated updates with Ansible
- Backup for the TrueNAS file share
- Off-site backup
- A second firewall
- IPv6
- A proper 19-inch rack
