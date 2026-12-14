# Branch Network Lab

VLAN segmentation for a four-department branch office, with router-on-a-stick inter-VLAN routing, DHCP, NAT to a simulated internet edge, and ACL policy between departments.

The branch had one flat network: one broadcast domain, one address range, nothing in the path that could say no. This lab splits it into four VLANs, puts every inter-department flow through a single routed boundary, and proves each allow and each deny with a test.

Case study deck: [Branch-Network-Lab.pptx](https://github.com/thomas2234444/Branch-network-Lab/blob/main/Branch-Network-Lab.pptx) covers the problem, the design choices, the verification plan and what I would change next.

## Topology

| Device | Model | Role |
| --- | --- | --- |
| R1 | 2911 | Branch edge. Router-on-a-stick with four subinterfaces, DHCP, ACLs, NAT, SSH. |
| R2 | 2911 | Simulated internet. Loopback 198.51.100.1/32 stands in for a public server. |
| SW1 | 2960-24TT | Ground floor access switch: tellers and printer, trunks to R1 and SW2. |
| SW2 | 2960-24TT | First floor access switch: operations, ATM, servers and manager. |
| PC-Teller1, PC-Teller2 | PC | Teller workstations, DHCP, VLAN 10. |
| Printer | Printer | Static 192.168.10.50, VLAN 10. |
| PC-Ops | PC | Operations workstation, DHCP, VLAN 20. |
| ATM | PC | Cash machine, static 192.168.30.10, VLAN 30. |
| Server | Server | HTTPS server, static 192.168.40.10, VLAN 40. |
| PC-Manager | PC | Management workstation, static 192.168.40.20, VLAN 40. |

## VLANs

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | TELLER | Tellers and printer |
| 20 | OPS | Operations |
| 30 | ATM | Cash machine |
| 40 | SERVERS | Server and management workstation |
| 999 | UNUSED | Native VLAN on both trunks, and where unused ports are parked |

## Addressing

| Device | Interface | Address | VLAN / note |
| --- | --- | --- | --- |
| R1 | Gi0/0.10 | 192.168.10.1/24 | VLAN 10 gateway |
| R1 | Gi0/0.20 | 192.168.20.1/24 | VLAN 20 gateway |
| R1 | Gi0/0.30 | 192.168.30.1/24 | VLAN 30 gateway |
| R1 | Gi0/0.40 | 192.168.40.1/24 | VLAN 40 gateway |
| R1 | Gi0/1 | 203.0.113.2/30 | To R2, NAT outside |
| R2 | Gi0/0 | 203.0.113.1/30 | To R1 |
| R2 | Loopback0 | 198.51.100.1/32 | Simulated public server |
| PC-Teller1 | NIC | 192.168.10.11/24 | DHCP, gateway 192.168.10.1 |
| PC-Teller2 | NIC | 192.168.10.12/24 | DHCP, gateway 192.168.10.1 |
| Printer | NIC | 192.168.10.50/24 | Static |
| PC-Ops | NIC | 192.168.20.11/24 | DHCP, gateway 192.168.20.1 |
| ATM | NIC | 192.168.30.10/24 | Static, gateway 192.168.30.1 |
| Server | NIC | 192.168.40.10/24 | Static, HTTPS enabled |
| PC-Manager | NIC | 192.168.40.20/24 | Static, gateway 192.168.40.1 |

## Connections

| From | Interface | To | Interface | Link |
| --- | --- | --- | --- | --- |
| R1 | Gi0/0 | SW1 | Gi0/1 | Trunk, native 999, allowed 10,20,30,40 |
| SW1 | Gi0/2 | SW2 | Gi0/1 | Trunk, native 999, allowed 10,20,30,40 |
| SW1 | Fa0/1 | PC-Teller1 | NIC | Access VLAN 10 |
| SW1 | Fa0/2 | PC-Teller2 | NIC | Access VLAN 10 |
| SW1 | Fa0/3 | Printer | NIC | Access VLAN 10 |
| SW2 | Fa0/1 | PC-Ops | NIC | Access VLAN 20 |
| SW2 | Fa0/2 | Server | NIC | Access VLAN 40 |
| SW2 | Fa0/3 | ATM | NIC | Access VLAN 30 |
| SW2 | Fa0/4 | PC-Manager | NIC | Access VLAN 40 |
| R1 | Gi0/1 | R2 | Gi0/0 | 203.0.113.0/30, simulated WAN |

## What was built

- Four VLANs plus an unused native VLAN, access ports assigned by department, both uplinks as 802.1Q trunks.
- Router-on-a-stick on R1: one subinterface per VLAN, each the default gateway for its subnet.
- DHCP pools TELLER and OPS on R1, with the printer, ATM, server and manager addresses excluded from the pools.
- Extended ACLs applied inbound per department: tellers blocked from the ATM and from the manager workstation, the ATM allowed to the server on HTTPS and DNS only, everything else denied.
- NAT overload on R1 for the internal subnets out to R2, so the branch leaves through one public address.
- SSH management with a local privilege 15 user, password encryption on, Telnet off.
- PortFast on the access ports, port security on the unused ports, and every unused port parked in VLAN 999.

## Verification

| Command | What it shows |
| --- | --- |
| `show vlan brief` | VLAN 10, 20, 30, 40, 999 active, with the right access ports in each |
| `show interfaces trunk` | Gi0/1 and Gi0/2 trunking, native VLAN 999, allowed list 10,20,30,40 |
| `show ip interface brief` | Gi0/0.10 to Gi0/0.40 and Gi0/1 all up/up |
| `show ip dhcp binding` | Teller and operations hosts bound from the correct pools |
| `show ip access-lists` | Match counters moving on the permit and deny lines |
| `show ip nat translations` | Teller to 198.51.100.1 translated to 203.0.113.2 |
| `show port-security interface Fa0/4` | Unused ports secured with no MAC learned |

Traffic tests, run from inside the VLAN rather than from the router:

| Test | Expected |
| --- | --- |
| PC-Teller1 to 192.168.40.10 (server) | Reply, permitted |
| PC-Teller1 to 192.168.40.20 (manager) | Destination host unreachable from R1, denied by the ACL |
| PC-Teller1 to 192.168.30.10 (ATM) | No reply, denied |
| ATM to 192.168.40.10 by ping | No reply, ICMP is not in the permit lines |
| ATM to https://192.168.40.10 in the browser | Page loads, the ACL permits TCP 443 |
| PC-Teller1 to 198.51.100.1 | Reply after NAT translation |
| PC-Manager to 192.168.10.11 | Reply, the ACLs filter on source, not destination |

## What broke and how I fixed it

The ATM could open the server's HTTPS page but its ping failed. The ATM ACL permits TCP 443 and UDP 53 to the server and denies the rest, so ICMP fell to the deny line. The link and the addressing were fine; the test was wrong, not the policy. The ACL match counters confirmed it, and the deny stayed in place.

Port security reported zero learned MAC addresses until traffic crossed the port. Not a fault: the address is learned from the first frame. A ping from the attached host and the address appeared.

## Files

| File | What it is |
| --- | --- |
| [Brach-Netwoek-Lab.pkt](https://github.com/thomas2234444/Branch-network-Lab/blob/main/Brach-Netwoek-Lab.pkt) | Packet Tracer topology with the full device configuration |
| [Branch-Network-Lab.pptx](https://github.com/thomas2234444/Branch-network-Lab/blob/main/Branch-Network-Lab.pptx) | Case study: problem, approach, solution, verification plan, next steps |

## How to run it

1. Open the `.pkt` file in Cisco Packet Tracer 8 or newer.
2. Give it a minute: DHCP and spanning tree converge, and the PCs pick up addresses from R1.
3. Start with `show vlan brief` on SW1, then work down the verification table.
4. To watch a deny happen, remove the ATM ACL from Gi0/0.30 and retry the ping to the server.

## Skills covered

VLANs and 802.1Q trunking, router-on-a-stick inter-VLAN routing, DHCP pool design, extended ACLs matching on protocol and port, NAT overload, SSH hardening, port security, and a verification plan that tests denials as well as permits.
