# Computer Networks End-Semester Practice Objective Bank

**Course:** Computer Networks (`CSA01C3203` / `CSAI321`) · **Written Exam Sections A & B Format**  
*Includes: 25 Multiple-Choice Questions · 2 Column-Matching Sets · 10 Comprehension / Fill-in-the-Blanks · 10 True / False · Complete Answer Key*  
*(Covers Units 1–6 / Lectures 1–24, with strong coverage of Post-MidSem Routing, Security, Link, Physical, and Cloud-at-Scale topics.)*

---

## Part A: Multiple-Choice Questions (25 Questions)

### Unit 1–2: Internet Core, Layering, HTTP/TLS, DNS & CDN
**1.** Why does packet switching generally achieve higher link utilization than circuit switching for bursty web traffic?
- A. It reserves a dedicated end-to-end bandwidth path before transmission
- B. It uses statistical multiplexing so multiple flows dynamically share link capacity on demand
- C. It eliminates all queuing and processing delays at routers
- D. It disables retransmission on packet loss

**2.** Which pair correctly matches a network device with the highest OSI layer it inspects for normal forwarding?
- A. Hub → Layer 2; Switch → Layer 3
- B. Switch → Layer 2; Router → Layer 3
- C. Router → Layer 2; Switch → Layer 1
- D. Repeater → Layer 3; Router → Layer 4

**3.** Which HTTP version eliminated transport-layer Head-of-Line (HoL) blocking across multiplexed streams by running over QUIC (UDP)?
- A. HTTP/1.0
- B. HTTP/1.1
- C. HTTP/2
- D. HTTP/3

**4.** During a TLS handshake, why does the browser verify the server's digital certificate against a trusted Certificate Authority (CA)?
- A. To discover the server's private IPv4 address inside a VPC
- B. To prevent the server from using HTTP/2 multiplexing
- C. To authenticate the server's identity and bind its public key to its domain name against MITM impersonation
- D. To assign an ephemeral TCP source port to the client

**5.** Which DNS record type maps a domain name directly to another canonical domain name (alias) rather than an IPv4 address?
- A. `A`
- B. `AAAA`
- C. `CNAME`
- D. `MX`

### Unit 3: Transport Layer, RDT, Congestion Control & Load Balancing
**6.** In Go-Back-N (GBN) with window size $N = 4$, frames `0, 1, 2, 3` are transmitted and frame `1` is lost, while `2` and `3` arrive intact at the receiver. Assuming cumulative ACKs and no out-of-order buffering at the receiver, what does the receiver do?
- A. Buffers `2` and `3` and sends selective NAK for `1`
- B. Discards `2` and `3`, and continues sending `ACK 0` (expecting `1`)
- C. Accepts `2` and `3` and delivers them to the application immediately
- D. Doubles the sender's `cwnd`

**7.** A TCP sender has `cwnd = 16 MSS` and `ssthresh = 32 MSS`. It receives **3 duplicate ACKs** (Fast Retransmit / Fast Recovery). In standard TCP Reno, what are the updated values immediately after Fast Retransmit (before inflation/recovery finishes)?
- A. `ssthresh = 8 MSS`, `cwnd = 1 MSS`
- B. `ssthresh = 8 MSS`, `cwnd = 8 MSS` (or `ssthresh + 3`)
- C. `ssthresh = 16 MSS`, `cwnd = 16 MSS`
- D. `ssthresh = 32 MSS`, `cwnd = 1 MSS`

**8.** Why is an Application Load Balancer (ALB) required instead of a Network Load Balancer (NLB) when routing `/api/*` to microservice A and `/images/*` to microservice B?
- A. NLB cannot forward TCP packets across Availability Zones
- B. ALB operates at Layer 7 and inspects HTTP URL paths and host headers; NLB operates at Layer 4
- C. NLB does not support health checks
- D. ALB bypasses TCP handshakes completely

### Unit 4: Network Layer — IPv4, CIDR, Subnetting, NAT, DHCP, ICMP & IPv6
**9.** In AWS VPC, a subnet is assigned the CIDR block `10.0.4.0/26`. How many **usable IPv4 addresses** are available for EC2 instances/ENIs in this subnet?
- A. 64
- B. 62
- C. 59
- D. 54

**10.** Which statement accurately distinguishes a **Public Subnet** from a **Private Subnet** inside an AWS VPC?
- A. Public subnets always use `192.168.0.0/16`, while private subnets use `10.0.0.0/8`
- B. A subnet is public if its associated Route Table has a route (`0.0.0.0/0`) pointing to an Internet Gateway (IGW)
- C. Private subnets have no Route Table entries at all
- D. Public subnets do not reserve 5 AWS IP addresses

**11.** What allows thousands of private hosts behind a single public IPv4 address (PAT / NAPT) to maintain simultaneous connections to external web servers?
- A. Rewriting the MAC address in every Internet packet
- B. Translating both private source IP and source port into `(public IP, unique translated port)` in a NAT translation table
- C. Assigning each private host an IPv6 link-local address
- D. Using ICMP Echo Reply packets to carry HTTP payloads

**12.** When running `traceroute` across multiple routers, how does the tool discover each intermediate router hop?
- A. Each router replies to an ARP broadcast from the source
- B. The sender increments the IP `TTL` starting from `1, 2, 3, ...`; each router that decrements `TTL` to `0` drops the packet and sends back **ICMP Time Exceeded (Type 11)**
- C. Routers append their hostnames to the TCP Urgent Pointer
- D. Each router forwards packets with `TTL = 0` to the destination

**13.** Which of the following is a valid **private RFC 1918** IPv4 address block?
- A. `172.32.0.0/16`
- B. `192.169.1.0/24`
- C. `172.16.0.0/12`
- D. `11.0.0.0/8`

### Unit 5: Routing & Network Security
**14.** Which pair correctly matches a routing protocol with its underlying algorithm and primary metric?
- A. RIP → Dijkstra (Link-State), Bandwidth
- B. OSPF → Bellman-Ford (Distance-Vector), Hop Count
- C. OSPF → Dijkstra (Link-State), Link Cost (typically inverse bandwidth); RIP → Bellman-Ford, Hop Count (max 15)
- D. BGP → Dijkstra, Minimum Latency

**15.** What problem does **Poisoned Reverse** (combined with Split Horizon) mitigate in Distance-Vector routing?
- A. MAC address table flooding on switches
- B. Count-to-infinity routing loops between neighbouring routers when a link fails
- C. Hidden-terminal collisions in WiFi
- D. TCP Slow Start overshoot

**16.** How do **AWS Security Groups** differ from **Network ACLs (NACLs)**?
- A. Security Groups are stateless and operate at the subnet level; NACLs are stateful and operate at the instance level
- B. Security Groups are stateful, support Allow rules only, and attach to ENIs/instances; NACLs are stateless, evaluate numbered Allow/Deny rules in order, and attach to subnets
- C. Both Security Groups and NACLs support explicit Deny rules
- D. NACLs automatically allow return traffic without explicit outbound rules

**17.** Which AWS security service specifically inspects Layer-7 HTTP/HTTPS requests to block SQL injection (SQLi), cross-site scripting (XSS), and malicious IP patterns?
- A. AWS Shield Standard
- B. AWS WAF (Web Application Firewall)
- C. VPC Flow Logs
- D. AWS Certificate Manager (ACM)

**18.** Why does **BGP** (Border Gateway Protocol) use **AS-PATH** and policy-based routing instead of pure hop count?
- A. BGP only runs inside a single LAN switch
- B. Autonomous Systems (ISPs/enterprises) route based on business agreements (customer/peer/provider policies) and use AS-PATH to prevent inter-domain loops
- C. BGP uses 48-bit MAC addresses instead of IP prefixes
- D. BGP cannot carry CIDR prefixes

### Unit 6: Data Link Layer, Physical Layer & Cloud at Scale
**19.** What is the primary purpose of **ARP (Address Resolution Protocol)**?
- A. Resolving a domain name like `example.com` into an IPv4 address
- B. Resolving a known next-hop IPv4 address on the local LAN into its 48-bit MAC address
- C. Assigning a dynamic IP address to a new laptop
- D. Detecting bit errors in an Ethernet frame

**20.** Why does **WiFi (IEEE 802.11)** use **CSMA/CA** (Collision Avoidance) with link-layer ACKs instead of Ethernet's **CSMA/CD** (Collision Detection)?
- A. WiFi frames do not have MAC addresses
- B. Wireless transceivers cannot reliably sense collisions while transmitting on the shared RF medium (self-interference and hidden-terminal problem)
- C. WiFi uses dedicated full-duplex twisted-pair cables
- D. CSMA/CA guarantees zero packet loss without ACKs

**21.** A sender transmits data over a noisy link and appends a 3-bit **CRC** remainder computed with generator polynomial $G = 1001$ (degree 3). How many zero bits are appended to the message before performing binary XOR division?
- A. 1
- B. 2
- C. 3
- D. 4

**22.** According to the **Shannon–Hartley theorem** ($C = B \log_2(1 + \text{SNR})$), if a channel has bandwidth $B = 4\text{ kHz}$ and signal-to-noise ratio $\text{SNR} = 15$ (linear), what is the theoretical maximum error-free capacity $C$?
- A. $4\text{ kbps}$
- B. $12\text{ kbps}$
- C. $16\text{ kbps}$
- D. $60\text{ kbps}$

**23.** Why does **VPC Peering** scale poorly when connecting $N = 10$ VPCs that all need full-mesh connectivity, and which AWS service solves this?
- A. VPC Peering requires $\frac{N(N-1)}{2} = 45$ peering links and is non-transitive; **AWS Transit Gateway (TGW)** replaces the mesh with a hub-and-spoke topology
- B. VPC Peering only supports IPv6; Internet Gateway solves it
- C. VPC Peering costs $N^2$ elastic IPs; NAT Gateway solves it
- D. VPC Peering cannot cross Availability Zones; ALB solves it

**24.** An EC2 instance in a **private subnet** needs to read objects from **Amazon S3** without sending traffic over the public Internet or paying NAT Gateway data-processing charges. What should you configure?
- A. An Internet Gateway attached to the private subnet
- B. A **Gateway VPC Endpoint** for S3 added to the private subnet's route table
- C. A Classic Load Balancer
- D. A Public IPv4 address on the EC2 instance

**25.** Which statement accurately compares **AWS Site-to-Site VPN** and **AWS Direct Connect**?
- A. VPN is a dedicated physical fibre circuit; Direct Connect runs over the public Internet
- B. Site-to-Site VPN creates an encrypted IPsec tunnel over the public Internet (fast to provision, variable latency); Direct Connect provides a dedicated private physical fibre link (predictable latency, high bandwidth, takes weeks/months to provision)
- C. Direct Connect encrypts traffic by default at Layer 1 without needing IPsec or MACsec
- D. Neither can connect an on-premises data centre to an AWS VPC

---

## Part B: Column Matching (2 Sets × 5 = 10 Questions)

### Set 1: Protocols, Ports & Layers
Match each protocol/mechanism on the left with its primary role or default port on the right:

| Item | Column A | Column B Options |
| :---: | :--- | :--- |
| **1** | SMTP (Mail Submission / Relay) | `A.` Resolves IPv4 → MAC on local LAN |
| **2** | DNS | `B.` TCP/UDP Port 53 |
| **3** | HTTPS (HTTP over TLS) | `C.` TCP Port 25 / 587 |
| **4** | ARP | `D.` TCP Port 443 |
| **5** | DHCP | `E.` Dynamic IP, mask, gateway via UDP 67/68 |

### Set 2: AWS Networking & Security Components
Match each AWS service/component on the left with its primary function on the right:

| Item | Column A | Column B Options |
| :---: | :--- | :--- |
| **1** | Route 53 | `A.` Stateful instance/ENI-level traffic filter |
| **2** | Security Group | `B.` Stateless subnet-level Allow/Deny filter |
| **3** | Network ACL (NACL) | `C.` Authoritative DNS & latency/health routing |
| **4** | NAT Gateway | `D.` Managed TLS/SSL certificate provisioning |
| **5** | ACM | `E.` Outbound Internet access for private-subnet instances |

---

## Part C: Fill in the Blanks (10 Questions)

1. The four sources of nodal packet delay at a router are processing delay, __________ delay, transmission delay ($L/R$), and propagation delay ($d/s$).
2. A server-side REST API must remain __________ so that each HTTP request contains all the information needed to process it independently.
3. In TCP, the sender's maximum unacknowledged data in flight is bounded by $\min(\text{cwnd}, \text{\_\_\_\_\_\_\_\_\_\_})$.
4. In Selective Repeat, the receiver maintains a window and __________ out-of-order packets arriving within its receive window rather than discarding them.
5. An IPv4 subnet mask `255.255.255.224` corresponds to CIDR prefix length `/__________`.
6. Every time a router forwards an IPv4 packet, it decrements the __________ field by 1 and recomputes the IP header checksum.
7. In OSPF, routers flood Link-State Advertisements (LSAs) so every router builds the same topology graph and runs __________'s shortest-path algorithm locally.
8. Unlike a switch (which breaks up collision domains per port), a router separates __________ domains.
9. In IEEE 802.11 WiFi, the optional control handshake __________ / __________ helps mitigate the **hidden terminal problem** by reserving the wireless channel around both sender and receiver.
10. When transmitting a frame across multiple hops (`Host A -> Router 1 -> Host B`), the source and destination __________ addresses stay constant end-to-end, whereas the source and destination __________ addresses change at every hop.

---

## Part D: True / False (10 Questions)

1. **(T / F)** Increasing a single fast link's rate from 1 Gbps to 10 Gbps always increases end-to-end throughput by 10× even if another link in the path is 100 Mbps.
2. **(T / F)** HTTP/1.1 introduced persistent connections (`Keep-Alive`) by default so multiple sequential requests can reuse one TCP connection.
3. **(T / F)** UDP guarantees ordered, lossless delivery as long as its checksum passes.
4. **(T / F)** In TCP congestion control, a **timeout** causes a harsher reduction (`cwnd` reset to `1 MSS`) than **3 duplicate ACKs** (`cwnd` halved to `ssthresh`).
5. **(T / F)** Classful addressing wasted huge IPv4 blocks (Class A `/8`, Class B `/16`), which CIDR replaced using arbitrary variable-length prefix masks (`/n`).
6. **(T / F)** Because Security Groups are stateful, an inbound rule allowing TCP port 443 automatically permits the outbound response packets for that connection.
7. **(T / F)** An Ethernet switch learns MAC-to-port mappings by inspecting the **destination** MAC address of incoming frames.
8. **(T / F)** A 1-bit parity check can detect any 2-bit burst error in a frame.
9. **(T / F)** In the physical layer, Manchester encoding embeds a clock transition in the middle of every bit period, avoiding long runs of constant voltage.
10. **(T / F)** VPC Peering is transitive: if VPC A peers with VPC B, and VPC B peers with VPC C, then VPC A can automatically route traffic to VPC C through VPC B.

---

## Answer Key & Explanations

### Part A: Multiple Choice
1. **B** — Packet switching shares link capacity dynamically via statistical multiplexing.
2. **B** — Hubs/repeaters = Layer 1; Switches = Layer 2 (MAC); Routers = Layer 3 (IP).
3. **D** — HTTP/3 runs over QUIC (UDP), giving independent stream loss recovery without TCP HoL blocking.
4. **C** — CA-signed certificates authenticate the server's identity and bind its public key to the domain.
5. **C** — `CNAME` aliases one domain name to another canonical domain name (`A` → IPv4, `AAAA` → IPv6, `MX` → mail server).
6. **B** — GBN receivers discard out-of-order packets (`2`, `3`) and resend cumulative `ACK 0`.
7. **B** — On 3 duplicate ACKs, `ssthresh = cwnd / 2 = 8 MSS` and `cwnd = ssthresh = 8 MSS` (Fast Recovery; `ssthresh + 3` if counting the 3 dup ACKs during Fast Recovery).
8. **B** — ALB is Layer 7 (HTTP path/host routing); NLB is Layer 4 (TCP/UDP IP+port).
9. **C** — `/26` has $2^{32-26} = 2^6 = 64$ total IPs; AWS reserves **5** IPs (`.0` network, `.1` VPC router, `.2` DNS, `.3` future use, `.63` broadcast), leaving $64 - 5 = \mathbf{59}$ usable IPs.
10. **B** — Public vs. private subnet in AWS is determined by whether the subnet's Route Table sends `0.0.0.0/0` to an Internet Gateway (IGW).
11. **B** — PAT maps `(private IP, private port)` ↔ `(public IP, unique external port)`.
12. **B** — `traceroute` increments TTL `1, 2, ...` and collects ICMP Time Exceeded (Type 11) replies from each hop.
13. **C** — RFC 1918 private blocks are `10.0.0.0/8`, `172.16.0.0/12` (`172.16.0.0`–`172.31.255.255`), and `192.168.0.0/16`.
14. **C** — OSPF = Link-State (Dijkstra, cost); RIP = Distance-Vector (Bellman-Ford, hop count max 15).
15. **B** — Poisoned reverse advertises unreachable/learned routes back with metric $\infty$ to stop count-to-infinity loops.
16. **B** — Security Groups = stateful, Allow-only, instance/ENI-level; NACLs = stateless, numbered Allow+Deny, subnet-level.
17. **B** — AWS WAF inspects Layer-7 HTTP/HTTPS traffic for SQLi/XSS/rate rules.
18. **B** — BGP is an inter-AS policy protocol using AS-PATH for loop prevention and commercial routing policies.
19. **B** — ARP maps a local IPv4 address to its 48-bit MAC address.
20. **B** — Wireless nodes cannot listen for collisions while transmitting (self-deafening) and face hidden terminals, so 802.11 uses CSMA/CA + ACKs.
21. **C** — Generator `1001` has 4 bits (degree $r = 3$), so append **3 zero bits** (`000`) before XOR division.
22. **C** — $C = 4{,}000 \times \log_2(1 + 15) = 4{,}000 \times \log_2(16) = 4{,}000 \times 4 = \mathbf{16{,}000\text{ bps} = 16\text{ kbps}}$.
23. **A** — Full mesh peering requires $\frac{10 \times 9}{2} = 45$ links and is non-transitive; **Transit Gateway** provides a scalable hub-and-spoke router.
24. **B** — A **Gateway VPC Endpoint** routes S3 traffic privately over the AWS backbone directly from the private subnet's route table.
25. **B** — Site-to-Site VPN = encrypted IPsec over public Internet; Direct Connect = dedicated private physical fibre link.

### Part B: Column Matching
- **Set 1:** `1 → C`, `2 → B`, `3 → D`, `4 → A`, `5 → E`
- **Set 2:** `1 → C`, `2 → A`, `3 → B`, `4 → E`, `5 → D`

### Part C: Fill in the Blanks
1. **queuing** (or queueing)
2. **stateless**
3. **rwnd** (receive window / advertised window)
4. **buffers** (or stores)
5. **`27`** (`255.255.255.224` = `11111111.11111111.11111111.11100000` → $24 + 3 = 27$)
6. **TTL** (Time to Live)
7. **Dijkstra**
8. **broadcast**
9. **RTS / CTS** (Request to Send / Clear to Send)
10. **IP** (Layer 3); **MAC** (Layer 2)

### Part D: True / False
1. **False** — End-to-end throughput is limited by the **bottleneck link** ($\min R_i = 100\text{ Mbps}$).
2. **True** — Persistent HTTP/1.1 connections reuse one TCP socket by default.
3. **False** — UDP provides only best-effort delivery (no ordering, no retransmission, no flow/congestion control).
4. **True** — Timeout resets `cwnd = 1 MSS` (Slow Start); 3 duplicate ACKs triggers Fast Retransmit/Recovery (`cwnd = cwnd/2`).
5. **True** — CIDR eliminates rigid Class A/B/C boundaries with variable `/prefix` masks.
6. **True** — Stateful Security Groups automatically track connections and allow return traffic.
7. **False** — Switches learn from the **source** MAC address of incoming frames (and forward based on destination MAC).
8. **False** — Single-bit parity fails when an **even** number of bits (like 2 bits) flip, because parity stays unchanged.
9. **True** — Manchester encoding guarantees a transition mid-bit (`0→1` or `1→0`) for self-clocking.
10. **False** — VPC Peering is **strictly non-transitive**; A–B and B–C peering does not connect A to C.
