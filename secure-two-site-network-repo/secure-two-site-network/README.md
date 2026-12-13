# Secure Two-Site Enterprise Network (Cisco Packet Tracer)

A two-site enterprise network lab: an HQ and a branch office connected over a WAN, with shared internet access through an ISP. It uses VLAN segmentation, LACP EtherChannels, Layer 3 switching, OSPF, PAT, DHCP, ACLs, SSHv2, port security and centralized Syslog/TFTP.

![Topology](topology/topology.png)

## What it demonstrates

| Area | Implementation |
|---|---|
| Switching | VLANs, 802.1Q trunks with a dedicated native VLAN (999), LACP EtherChannels, allowed-VLAN lists per trunk |
| Routing | Inter-VLAN routing with SVIs on multilayer switches, single-area OSPF, loopbacks as router IDs, default route origination |
| NAT | PAT on the edge router; only Sales, Finance (HQ) and Sales, Guests (branch) can reach the internet |
| Addressing | DHCP on the multilayer switches; static addressing for servers and management |
| Security | Guest VLAN ACLs (inbound and outbound), SSH-only management from VLAN 99 (VTY ACL), port security (sticky MAC), BPDU guard and PortFast, unused ports shut down in a blackhole VLAN |
| Management | Syslog, TFTP configuration backups, NTP (see limitations) |

## Scenario

A company has a headquarters and a branch office. HQ has Sales, Finance, Servers and Management VLANs. The branch has Sales and a restricted Guests network. Goals: segment by department, route across the WAN, share one internet connection, keep guests limited to the internet only, keep servers and management off the internet, and restrict device management to a management VLAN over SSH.

## Addressing summary

| Site | VLAN | Name | Subnet |
|---|---|---|---|
| HQ | 10 | Sales | 192.168.10.0/24 |
| HQ | 20 | Finance | 192.168.20.0/24 |
| HQ | 30 | Servers | 192.168.30.0/24 |
| HQ | 99 | Management | 192.168.99.0/24 |
| Branch | 10 | Sales | 172.16.10.0/24 |
| Branch | 50 | Guests | 172.16.50.0/24 |
| Branch | 99 | Management | 172.16.99.0/24 |

Links: HQ-R1 to HQ-SW `10.0.1.0/30`, BR-R2 to BR-SW `10.0.2.0/30`, HQ-R1 to BR-R2 (WAN) `10.0.0.0/30`, HQ-R1 to ISP `203.0.113.16/30`. Loopbacks `10.255.0.1` to `10.255.0.4` (routers and multilayer switches), `8.8.8.8` on the ISP. The full tables are in the [documentation PDF](docs/Network_Project_Documentation.pdf).

## How to use

1. Open the topology in Cisco Packet Tracer (add your `.pkt` file to the repo root if you publish it).
2. Paste each device's configuration from [`configs/devices/`](configs/devices) (or the combined [`configs/all_devices.txt`](configs/all_devices.txt)).
3. Add `clock rate` on the DCE end of each serial link (`show controllers`).
4. Set the end-device addresses listed at the top of `all_devices.txt` and turn on the Syslog, NTP and TFTP services on the servers.

## Verification

| Test | Screenshot |
|---|---|
| EtherChannels up (SU/P) | [HQ-SW](screenshots/01-hq-sw-etherchannel-summary.png), [BR-SW](screenshots/02-br-sw-etherchannel-summary.png) |
| Trunks and allowed VLANs | [HQ-SW](screenshots/03-hq-sw-trunks.png), [BR-SW](screenshots/04-br-sw-trunks.png) |
| OSPF routes and default route | [HQ-R1](screenshots/05-hq-r1-routing-table.png) |
| DHCP | [PC2](screenshots/06-dhcp-pc2.png) |
| Inter-VLAN and cross-WAN connectivity | [inter-VLAN](screenshots/07-inter-vlan-ping.png), [cross-WAN](screenshots/08-cross-wan-ping.png) |
| PAT to the internet | [ping](screenshots/09-ping-internet-pat.png), [translations](screenshots/10-nat-translations.png) |
| Guest ACLs | [guest test](screenshots/11-guest-acl-test.png), [isolation from HQ](screenshots/12-guest-isolation-from-hq.png) |
| SSH and VTY ACL | [allowed](screenshots/13-ssh-from-management-pc.png), [refused](screenshots/14-ssh-refused-from-sales-vlan.png) |
| Port security | [HQ-AS1](screenshots/15-port-security.png) |
| BPDU guard | [rogue switch](screenshots/16-bpdu-guard-rogue-switch.png), [err-disabled port](screenshots/17-bpdu-guard-err-disabled.png) |
| Syslog and TFTP | [Syslog](screenshots/18-syslog-server.png), [TFTP](screenshots/19-tftp-backups.png) |

## Known limitations

- **NTP** is configured on all devices, but Packet Tracer's NTP and its show commands are unreliable, so synchronization could not be demonstrated.
- **The ISP is simulated.** `8.8.8.8` is a loopback on a router, so only ICMP is testable.
- **Internet blocking for servers and management** relies on the NAT ACL (and the ISP having no return route). A production network would add firewall rules.
- **EtherChannel settings** are applied to member ports because Packet Tracer does not accept trunk commands on Port-channel interfaces.
- Lab credentials (`admin` / `Admin@123`) are in the configs. Change them for any real use.

## Repository layout

```
.
├── README.md
├── docs/Network_Project_Documentation.pdf
├── configs/
│   ├── all_devices.txt
│   └── devices/            (one file per device)
├── topology/topology.png
└── screenshots/
```

## Skills

VLANs, 802.1Q, EtherChannel (LACP), inter-VLAN routing, OSPF, NAT/PAT, ACLs, DHCP, SSH, port security, BPDU guard, Syslog, TFTP, Cisco IOS, Packet Tracer.
