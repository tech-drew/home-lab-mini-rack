# Lessons Learned

v1 did its job as a prototype: it showed me what I didn't know before I spent significantly more money on v2.

## What v1 taught me

My goals for v1 were a basic VLAN design, core services and hands-on time with hypervisors. You don't know what you don't know, so I also used it to find my needs and gaps.

| Gap | What it meant | Where it stands |
|---|---|---|
| 1G network | 10G would be a huge help within the LAN | Only the fw01 to RB5009 link is 10G. More is planned in v1.4 and v1.5 |
| No dedicated firewall, little security visibility | Firewall visibility was a known weakness | Addressed in v1.2 with OPNsense, Suricata and ntopng. Since January 2027, firewall logs go to Loki with a Grafana dashboard |
| J5005 CPU | Limited some workloads | infra01 has faster cores; services have not moved yet |

Security concerns are largely why none of my services are internet-facing.

## Documented is not the same as enforced

Comparing the exported router config with my own v1 design showed gaps. There was no final drop between VLANs, so Guest and IoT could reach other VLANs, including Servers and Management. I fixed this in [v1.1](v1.1-rb5009-firewall-cleanup.md).

## Technical lessons from the cutover

| Problem | Cause | Fix |
|---|---|---|
| 10G link came up but passed no traffic | Spanning tree on the RB5009 kept the port closed | Set `edge=yes` on the port. The CRS309 will need the same |
| Copper SFP to the modem did not link | It did not link with speed on auto | Fixed the speed at `1000Base-CX-SGMII full-duplex` |
| Kea DHCP could not start | Dnsmasq already held the port | Turned Dnsmasq off |
| Unbound stopped | A catch-all DNS name can't share a domain with single host names | Listed each internal site by name |
| Proxmox web terminals broke | HAProxy sent them to different nodes | Used `balance source` |
| About 96% of blocked DNS lookups were for `stats.grafana.org` | Usage reporting in Alloy and Loki | Turned off usage reporting |

The last one only showed up because DNS reporting was new.

Details are in the [v1.2 cutover page](v1.2-opnsense-cutover.md).

## Default deny also blocks maintenance

In January 2027 I found that one Proxmox node's certificate had expired. Its daily renewal had been failing since November, before the cutover. I don't know what caused the first failures, but fw01 was blocking it too, because the nodes have no internet access. I added a narrow rule that allows only what renewal needs.

The firewall did its job. What I was missing was an alert for a job that fails quietly.

## Working with AI

I created the high-level design and had monitored AI sessions (Claude) do the legwork.

This also changed a design decision. My [Firewalla + UniFi Design](../v2-automated-infrastructure-foundation/docs/design-history/2026-11-firewalla-unifi-design.md) aimed for simpler networking because my complexity budget was a real concern. AI can now take on a good chunk of that complexity by assisting with problem solving, so it mattered less. Together with cost, that is why I chose OPNsense and my existing MikroTik gear.

## Still open

This is a home lab, and backups are a known gap. VMs and containers back up to Proxmox Backup Server. TrueNAS storage is mirrored but not backed up: a mirror protects against a failed drive, not against deletion, fire or theft. I also have no off-site backup, so the lab does not meet the 3-2-1 rule. I'm considering both for a future design change.
