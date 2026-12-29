# Home Lab v1 to v2 Migration

My lab is at v1.2 and I'm working on v1.3. The firewall is now OPNsense on its own machine. infra01 came online on December 28, 2026, but no services have moved to it yet.

## Versions

| Version | Milestone | Status |
|---|---|---|
| v1.0 | [Lego rack prototype](../v1-lego-infrastructure-prototype/README.md) | Done |
| v1.1 | [RB5009 firewall cleanup](v1.1-rb5009-firewall-cleanup.md) | Done 2026-12-13 |
| v1.2 | [OPNsense cutover](v1.2-opnsense-cutover.md) | Done 2026-12-27, remaining tests passed 2026-12-28 |
| v1.3 | [infra01 replaces the Wyse cluster](v1.3-infra01.md) | In progress |
| v1.4 | CRS309 10G switch | Planned, switch not bought |
| v1.5 | Backups and TrueNAS on 10G | Planned |
| v2.0 | Talos Kubernetes cluster, Terraform for the firewall and switches | Planned |

## How it is connected today

```mermaid
flowchart TD
    modem["ISP modem"] -- "1G copper SFP" --> fw01["fw01: OPNsense<br/>routing, firewall, DHCP, DNS, IPS"]
    fw01 -- "10G DAC" --> rb["MikroTik RB5009<br/>Layer 2 switch and Wi-Fi controller"]
    rb -- 1G --> ap["cAP ax access point"]
    rb -- 1G --> wyse["4 Dell Wyse 5070<br/>Proxmox cluster"]
    rb -- 1G --> infra["infra01: Proxmox VE<br/>no services yet"]
    rb -- 1G --> nas["TrueNAS"]
    rb -- 1G --> pbs["Proxmox Backup Server"]
```

The only 10G link is between fw01 and the RB5009. The [network design](../v2-automated-infrastructure-foundation/docs/networking/network-design.md) covers VLANs and the target layout.

## What is next

To finish v1.3, I will:

1. List every guest on the Wyse cluster.
2. Verify the backups and restore one VM as a test.
3. Measure speeds with iperf3.
4. Move guests one at a time, keep the same addresses and test each one.
5. Leave the Wyse nodes off for two weeks, then wipe them.

After that:

- **v1.4:** add a MikroTik CRS309 10G switch.
- **v1.5:** move Proxmox Backup Server, then TrueNAS, to 10G.
- **v2.0:** build a three-node Talos Kubernetes cluster, and move the firewall and switch configuration to Terraform.

## Why small steps

Each step changes one part of the lab, so I can test it before starting the next.

- In v1.1, I changed the firewall rules in phases, starting with a backup.
- In v1.2, I built and tested fw01 on the bench before the cutover. The old routing settings on the RB5009 are disabled, not deleted, so I can go back. I have not tested that rollback.
- In v1.3, I will move one guest at a time and keep the Wyse nodes until everything has been tested.

The order can change. On December 28, 2026, I moved infra01 ahead of the 10G switch because it needs no purchase and retires devices sooner.

See [lessons learned](lessons-learned.md) for what has gone wrong so far.
