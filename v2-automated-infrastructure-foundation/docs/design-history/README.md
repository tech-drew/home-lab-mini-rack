# v2 design history

I published two v2 designs that I never built as v2. The design I am building now is the third. I'm keeping the first two so you can see how my thinking changed.

| | MikroTik-Only (August 2026) | Firewalla + UniFi (November 2026) | OPNsense + MikroTik (December 2026) |
|---|---|---|---|
| Edge | MikroTik RB5009 | Firewalla VM on a Proxmox edge host | OPNsense on a Lenovo M90q |
| Switching | RB5009 | UniFi switches | RB5009, plus a CRS309 10G switch (planned) |
| Wi-Fi | MikroTik cAP ax | UniFi access points | MikroTik cAP ax |
| Cluster | Proxmox | Six-node Proxmox running Kubernetes VMs | Three bare-metal Talos nodes (planned) |
| Status | Never built as v2 | Never built | The actual v2, being built |

## MikroTik-Only Design (August 2026)

[Read the archived design](2026-08-mikrotik-only-design.md), published August 31, 2026.

**What it was:** the v1 network carried forward, plus a Staging VLAN (70) and an out-of-band VLAN (98).

**What I liked:** it built on the network I already had. Both new VLANs are in the current design.

**Why I moved on:** complexity budget was a real concern. I wanted simpler networking so I could spend my effort on Kubernetes and automation.

**Replaced by:** the Firewalla + UniFi Design.

## Firewalla + UniFi Design (November 2026)

[Read the archived design](2026-11-firewalla-unifi-design.md), published November 14, 2026 and revised November 17, 2026.

**What it was:** Firewalla as a VM on a Proxmox edge host, UniFi switches and access points, and a six-node Proxmox cluster running Kubernetes VMs.

**What I liked:** it offered Wi-Fi roaming across several access points and a polished phone app, both better than what I have now. I have one access point, so roaming does not matter today.

**Why I moved on:**

- **Cost.** OPNsense is free, and I already owned the MikroTik gear and the Lenovo M90q machines. This design needed new UniFi switches and access points and a Firewalla subscription.
- **AI advancements.** AI has reached the point where I can offload a good chunk of the complexity to it for help with problem solving, so complexity mattered less.

**Replaced by:** the [OPNsense + MikroTik Design (December 2026)](../networking/network-design.md). The cluster changed too: three bare-metal Talos nodes that I can wipe and rebuild, with supporting services kept outside the cluster on infra01.

## Early concept diagrams (August 2026)

These were on the v2 page until December 2026. Neither was built.

<img width="1024" height="559" alt="Early v2 infrastructure concept" src="https://github.com/user-attachments/assets/41ecc83e-cf1b-41b2-b1bc-4c2f2d0eecd0" />

<img width="974" height="1024" alt="Early v2 rack concept" src="https://github.com/user-attachments/assets/9326d382-82f5-43f1-935b-49cb2f34ded0" />
