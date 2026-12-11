# Multi-Site Enterprise Network Simulation (Cisco Packet Tracer)

A three-site enterprise network (head office plus two branches) built and tested in Cisco Packet Tracer. It covers VLSM addressing, VLANs with router-on-a-stick, DHCP, DNS/HTTP, OSPF, NAT/PAT internet access, ACL segmentation, port security and SSH-only management. It finishes with a set of break-and-fix troubleshooting scenarios.

![Final topology](screenshots/topology.png)

## What's in this repo

| Path | Contents |
|---|---|
| `Enterprise-Network.pkt` | The Packet Tracer project file (open with Packet Tracer 8.x) |
| `configs/` | The configuration commands applied to every router and switch, plus the server settings |
| `screenshots/` | Verification output for each phase and each troubleshooting scenario |

## Topology

```
                 [Internet-Server 8.8.8.8]
                           |
                        [ISP-R]
                           |  Serial (203.0.113.0/30)
   [B1-R] ---------- [HQ-R] ---------- [B2-R]
     |                  |                 |
   [B1-SW]           [HQ-SW]           [B2-SW]
  Staff, Guest   Staff, IT, Guest,    Staff, Guest
                 Servers
```

| Device | Model | Role |
|---|---|---|
| HQ-R, B1-R, B2-R | Cisco 2911 | Site routers: inter-VLAN routing, DHCP, OSPF (HQ-R also handles NAT, the ACL and SSH) |
| ISP-R | Cisco 2911 + HWIC-2T | Simulated internet provider |
| HQ-SW, B1-SW, B2-SW | Cisco 2960 | Access switches with VLANs and a trunk to the router |
| Server | Server-PT | DNS and HTTP for `www.company.local` |
| Internet-Server | Server-PT | Public web server at `8.8.8.8` |

## IP addressing plan (VLSM, 10.10.0.0/16)

Subnets are sized to each segment's host count and allocated largest first.

| Segment | VLAN | Hosts | Network | Gateway |
|---|---|---|---|---|
| HQ Staff | 10 | 100 | 10.10.0.0/25 | 10.10.0.1 |
| HQ IT | 20 | 50 | 10.10.0.128/26 | 10.10.0.129 |
| B1 Staff | 10 | 50 | 10.10.0.192/26 | 10.10.0.193 |
| B2 Staff | 10 | 50 | 10.10.1.0/26 | 10.10.1.1 |
| HQ Guest | 30 | 25 | 10.10.1.64/27 | 10.10.1.65 |
| B1 Guest | 30 | 20 | 10.10.1.96/27 | 10.10.1.97 |
| B2 Guest | 30 | 20 | 10.10.1.128/27 | 10.10.1.129 |
| HQ Servers | 40 | 10 | 10.10.1.160/28 | 10.10.1.161 |
| WAN HQ–B1 | — | 2 | 10.10.1.176/30 | — |
| WAN HQ–B2 | — | 2 | 10.10.1.180/30 | — |
| HQ–ISP (public) | — | 2 | 203.0.113.0/30 | — |

### HQ switch port map

| Ports | VLAN |
|---|---|
| Fa0/1–5 | 10 Staff |
| Fa0/6–10 | 20 IT |
| Fa0/11–15 | 30 Guest |
| Fa0/20 | 40 Servers |
| G0/1 | 802.1Q trunk to HQ-R |
| All other ports | Administratively shut down |

## Build phases and verification

### 1. HQ site: VLANs, router-on-a-stick, DHCP, DNS/HTTP
Four VLANs share one router port through 802.1Q subinterfaces. HQ-R hands out addresses per VLAN through DHCP, and the server provides DNS and a web page.

- PCs received their DHCP addresses and could ping their gateways.
- Cross-VLAN pings worked, with TTL=127 confirming one routed hop.
- `nslookup www.company.local` resolved to the server.

![Inter-VLAN ping](screenshots/01-hq-site/inter-vlan-ping.png)

### 2. Branches and OSPF
Each branch has its own Staff and Guest VLANs and local DHCP. All three routers run single-area OSPF with explicit wildcard `network` statements, and passive interfaces on the LAN subinterfaces.

- `show ip ospf neighbor` showed both branches in the FULL state.
- The branch subnets appeared as `O` routes in HQ-R's routing table.

![OSPF neighbors and routes](screenshots/02-ospf/ospf-neighbors-and-routes.png)

### 3. Internet access with NAT/PAT
HQ-R holds a default route to the ISP and advertises it to the branches with `default-information originate`. All internal subnets are translated to one public IP using PAT (`overload`). The ISP has no routes to the private 10.x networks.

- A branch PC reached `8.8.8.8`. Tracert showed the path B1-R → HQ-R → ISP → server.
- `show ip nat translations` showed private addresses mapped to `203.0.113.2`.

![NAT translations](screenshots/03-nat/nat-translations.png)

### 4. ACL: Guest cannot reach IT
A named standard ACL is applied **outbound on the IT subinterface**, following the rule of placing a standard ACL close to its destination. It denies all three Guest subnets and permits everything else.

- Guest pings to IT were blocked, while Guest access to Staff and the internet still worked.
- IT pings to Guest also failed, because the replies were dropped. ACLs are stateless; allowing IT-initiated traffic only would need stateful filtering, such as a firewall or zone-based firewall.

![ACL config](screenshots/04-acl/acl-config.png)

### 5. Port security and SSH-only management
- **Port security:** one sticky MAC per access port, with violation mode shutdown. Plugging a rogue PC into Fa0/1 err-disabled the port. It was recovered with `shutdown` / `no shutdown` once the correct device was reconnected.
- **SSH:** SSHv2 with a local user account and RSA keys. The VTY lines accept SSH only (Telnet is refused), and an `access-class` limits logins to the IT VLAN.

![Port security violation](screenshots/05-security/port-security-violation.png)
![SSH allowed from IT, Telnet refused](screenshots/05-security/ssh-from-it-allowed-telnet-refused.png)

## Troubleshooting scenarios (break and fix)

Each fault was introduced on purpose and then diagnosed from the user's side first, before checking device configs.

| # | Fault introduced | User symptom | How it was found | Fix |
|---|---|---|---|---|
| 1 | `shutdown` on the B1-R WAN interface | B1 PCs got "Destination host unreachable" from their own gateway, for both HQ and the internet | OSPF neighbor 2.2.2.2 dropped; routes fell from 16 subnets to 12; HQ side showed **up/down**, B1 side **administratively down** | `no shutdown`; adjacency returned to FULL |
| 2 | HQ-SW Fa0/6 moved to VLAN 10 | The IT PC received a Staff-range IP and lost IT-only access | `show vlan brief` showed Fa0/6 in VLAN 10 | `switchport access vlan 20`, then renew DHCP |
| 3 | HQ trunk set to access mode | Every HQ VLAN lost its gateway at the same time | `show interfaces trunk` was empty | `switchport mode trunk` |
| 4 | DNS service stopped | Website unreachable by name, while ping by IP still worked | IP works but name fails, which points to DNS; the service was off | DNS service turned back on |

Screenshots for each scenario are in [`screenshots/06-troubleshooting`](screenshots/06-troubleshooting).

![WAN link down: interface up/down](screenshots/06-troubleshooting/1-wan-down-interface-up-down.png)

## Skills demonstrated
VLSM subnetting · VLANs and 802.1Q trunking · router-on-a-stick · DHCP · DNS · OSPF (single area, passive interfaces, default-route propagation) · NAT/PAT · standard ACLs · port security · SSHv2 hardening · structured troubleshooting with ping, tracert, nslookup and `show` commands

## Notes
- The credentials in `configs/HQ-R.txt` are lab-only values.
- HQ-R's serial port is `Serial0/3/0` because the HWIC-2T module sits in slot 3.
