# CCNA capstone | Routing and network security

**National Telecommunication Institute · CCNAv7 · August 2026**  
Cisco Packet Tracer · 7 routers · 9 switches · 4 contributors

Our team integrated VLANs, inter-VLAN routing, LACP EtherChannel and an OSPF backbone in one simulated network. I configured management access, traffic filtering, static NAT and time synchronization. Together we found and resolved ten configuration issues.

![Packet Tracer topology from the team report](images/01-Topology.png)

## The tricky part

An early ACL change allowed SSH more broadly than intended. We revisited the required flows and rebuilt the filter on R4. The final policy blocks SSH from the S3 subnet while allowing its switch to reach the NTP server.

![Final access list with test results](images/02-Access-Control.png)

## Verification

| Check | Evidence | Result |
| --- | --- | --- |
| R2 management | SSH from approved and unapproved hosts | Only PC6, PC7 and PC17 were permitted |
| S3 subnet | ACL 100 on R4 Gi0/0/1 inbound | TCP 443 and 21, ICMP and UDP 123 allowed. SSH blocked |
| Web server | `show ip nat translations` | Static mapping present. External reachability was outside the lab |
| Time service | `show ntp associations` | R7, S1 and S3 synchronized |

[Review my IOS excerpts](configs/README.md) · [R2 management](configs/R2.txt) · [R4 policy and NAT](configs/R4.txt)

The shared Packet Tracer file contains lab credentials. This public edition includes reviewed excerpts and redacted diagrams.

---

**Abdelrahman Waleed** · [Portfolio](https://abdelrahman-waleed17-portfolio.abdelwahab-k-9684.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/abdelrahmanwaleed17/)
