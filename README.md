<div align="center">

# OSPF and EIGRP Enterprise with ACL-Controlled NAT Access

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

Three branches, twelve VLANs and two routing protocols. Most VLANs reach the data center through PAT, and two VLANs are blocked from translation with deny lines in the ACL.

| Item | Detail |
|---|---|
| **Lab date** | 19 February 2026 |
| **Routing** | EIGRP 100 and OSPF area 0, redistributed on the routers |
| **VLANs** | 10 to 120 (192.168.1.0 to 192.168.12.0) |
| **Data center** | 200.100.100.2 |
| **Management** | SSH on R-2, Telnet on R-1 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### Access list permit and deny

VLANs 110 and 120 are denied, and the counters show the attempts (4 and 5 matches).

![Access list permit and deny](01-access-list-permit-and-deny.png)

### PAT translations

Permitted hosts share 200.100.100.1.

![PAT translations](02-pat-translations.png)

### Edge route table

The edge router learns part of the network from OSPF and part from EIGRP.

![Edge route table](03-edge-route-table.png)

### EIGRP external routes

`D EX` routes with administrative distance 170 came from OSPF.

![EIGRP external routes](04-eigrp-external-routes.png)

### EIGRP router route table

The full table on the EIGRP side.

![EIGRP router route table](05-eigrp-router-route-table.png)

### Ping data center

Ping to the data center: 0% loss.

![Ping data center](06-ping-data-center.png)

### Web page

The data center web page.

![Web page](07-web-page.png)

### SSH R2 route table

SSH to R-2, then `show ip route`.

![SSH R2 route table](08-ssh-r2-route-table.png)

### Show SSH

The active SSH session for user1.

![Show SSH](09-show-ssh.png)

### Telnet R1

Telnet to R-1.

![Telnet R1](10-telnet-r1.png)

### Telnet R1 second client

A second Telnet session.

![Telnet R1 second client](11-telnet-r1-second-client.png)

### Show users VTY

Both Telnet sessions on the vty lines, with their source addresses.

![Show users VTY](12-show-users-vty.png)

## Key Takeaways

- A deny line in a NAT ACL does not drop the packet, it only leaves it untranslated.
- EIGRP trusts its own routes (AD 90) more than external ones (AD 170).
- `show users` tells you who is logged in and from which address.

## Files

| File | Description |
|---|---|
| `OSPF-EIGRP-Enterprise-with-ACL-Controlled-NAT-Access.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-access-list-permit-and-deny.png` to `12-show-users-vty.png` | Verification screenshots |

*Lab completed on 19 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
