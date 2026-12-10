# Computer Networks (`CSAI321` / `CSA01C3203`) End-Semester Master Study Guide

**Course:** Computer Networks · **B.Tech CS & AI and B.Tech CS & DS (Semester 5)**  
**Official Syllabus & Format:** [End-Semester Exam Syllabus (PDF)](../05_Exam_Prep/CN_EndSem_Syllabus.pdf) · [Exam Pattern Summary](../05_Exam_Prep/endsem.txt)

---

## 1. End-Semester Exam Format (100 Marks Total)

| Section | Marks | Questions | Format & Rules |
| :--- | :---: | :---: | :--- |
| **Section A: Multiple Choice** | **30** | 15 × 2 marks | Attempt all 15 questions; write one option letter per question. |
| **Section B: Comprehension** | **10** | 5 × 2 marks | Scenario-based passage with 5 fill-in-the-blank questions; attempt all. |
| **Section C: Subjective** | **60** | 5 of 6 × 12 marks | Attempt any 5 of 6. Start each answer on a fresh page, answer parts in order, **include a clear labelled diagram**, show intermediate working, and state assumptions. |

> **Critical Exam Rules:** **Pen-and-paper exam (3 hours). Scientific calculators are PROHIBITED.** Expect clean powers of 2 for CIDR, RTT/delay, TCP `cwnd`, CRC XOR division, and Shannon capacity ($\log_2(1 + \text{SNR})$).

### End-Sem Prep Toolkit (`05_Exam_Prep/`)
| Resource | Purpose |
| :--- | :--- |
| [Official Syllabus (PDF)](../05_Exam_Prep/CN_EndSem_Syllabus.pdf) · [endsem.txt](../05_Exam_Prep/endsem.txt) | Official Units 1–6 topic scope (all 24 lectures) and 5 required numerical categories |
| [Sample Practice Paper (.docx)](../05_Exam_Prep/CN_Sample_Practice_Paper.docx) | Full 100-mark official sample end-term paper (Sections A, B, and C) |
| [Sample Paper Complete Solutions](../05_Exam_Prep/CN_Sample_Paper_Complete_Solutions.md) · [Q1–Q3 PDF](../05_Exam_Prep/CN_Sample_Paper_Solutions_Q1_to_Q3.pdf) | Full solutions including Q4 (ETag/304), Q5 (Multi-link delay), and Q6 (HTTP vs HTTPS Wireshark) |
| [Practice Objective Bank](../05_Exam_Prep/CN_Practice_Objective_Bank.md) | 25 MCQs + 2 Match Sets + 10 Blanks + 10 True/False + Answer Key |
| [Practice Subjective & Numerical Bank](../05_Exam_Prep/CN_Practice_Subjective_and_Numerical_Bank.md) | 12 diagram-compulsory subjective prompts + 15 calculator-free numericals across all 5 categories |
| [Past Assessments Archive](../05_Exam_Prep/Past_Assessments/) | Contest 1, Re-Contest, Bonus Sets, Mid-Sem 2026 Quiz & Solutions, and All 9 Subjective Questions |

---

## 2. Suggested Study Order (Post-MidSem Priority)

1. **Unit 5 — Routing & Network Security (Lectures 17–20):** Practice Dijkstra and Bellman-Ford routing tables, Count-to-Infinity + Poisoned Reverse, RIP vs OSPF vs BGP, Security Groups vs NACLs (ephemeral return ports!), and AWS WAF / Shield / ACM / Flow Logs.
2. **Unit 6 — Link Layer, Physical Layer & Cloud at Scale (Lectures 21–24):** Practice switch MAC learning vs flooding, ARP across local vs gateway hops, CSMA/CD vs CSMA/CA (RTS/CTS), CRC XOR remainder by hand, Shannon capacity ($C = B\log_2(1+\text{SNR})$), and VPC Peering vs Transit Gateway vs VPC Endpoints vs Direct Connect.
3. **Unit 4 — Network Layer Addressing & VPC Routing (Lectures 13–16):** Practice CIDR masks/ranges, VLSM subnetting with the **AWS 5-reserved-IPs rule** ($\text{Usable} = 2^{32-n} - 5$), Public vs Private Subnet Route Tables (IGW vs NAT Gateway), PAT, DHCP DORA, and `ping`/`traceroute` (ICMP Type 11).
4. **Unit 3 — Transport Layer, RDT & Load Balancing (Lectures 9–12):** Practice Go-Back-N vs Selective Repeat traces, TCP 3-way handshake & 4-way teardown, flow control ($\min(\text{cwnd}, \text{rwnd})$ + Zero-Window Probes), Slow Start / AIMD / Fast Retransmit / Fast Recovery traces, and ALB vs NLB.
5. **Units 1–2 — Internet Core, Layering, HTTP/TLS, DNS & CDN (Lectures 1–8):** Revisit nodal delays ($L/R, d/s$) and bottleneck throughput, OSI vs TCP/IP encapsulation, HTTP/1.1 vs HTTP/2 vs HTTP/3, ETag `304 Not Modified`, TLS handshake + SNI, recursive/iterative DNS + Route 53, and CloudFront.
6. **Finish with Timed Practice:** Attempt [CN_Sample_Practice_Paper.docx](../05_Exam_Prep/CN_Sample_Practice_Paper.docx) under 3-hour closed-book conditions with diagrams on every Section C question, then grade against [CN_Sample_Paper_Complete_Solutions.md](../05_Exam_Prep/CN_Sample_Paper_Complete_Solutions.md).

---

## 3. Quick Unit & Lecture Index

| Unit | Weeks | Core Topics | Lecture Notes (`01_Notes/`) |
| :--- | :---: | :--- | :--- |
| **1. How the Internet Works** | 1–2 | Edge/core, packet vs circuit switching, delays/throughput, OSI vs TCP/IP, devices, topologies, AWS Region/AZ/VPC | [001](../01_Notes/001.%20Computer%20Networks%20-%20Introduction.pdf) · [002](../01_Notes/002.%20Moving%20Data%20Through%20the%20Core.pdf) · [003](../01_Notes/003.%20OSI%20and%20TCP-IP%20Models.pdf) · [004](../01_Notes/004.%20Networking%20Devices,%20Topologies%20and%20the%20Cloud%20Network.pdf) |
| **2. Application Layer** | 3–4 | HTTP/1.1–3, REST, HTTPS/TLS handshake, ACM, SMTP/POP3/IMAP, CDNs/caching, DNS & Route 53 | [005](../01_Notes/005.%20Application%20Layer%20-%20Architecture,%20Protocols%20and%20APIs.pdf) · [006](../01_Notes/006.%20HTTPS%20and%20the%20TLS%20Handshake%20-%20Securing%20the%20Web.pdf) · [007](../01_Notes/007.%20Email%20Protocols,%20CDNs%20and%20Caching.pdf) · [008](../01_Notes/008.%20DNS%20-%20The%20Internet%20Phone%20Book%20and%20AWS%20Route%2053.pdf) |
| **3. Transport Layer** | 5–6 | Ports, multiplexing, UDP vs TCP, 3-way handshake, GBN/SR, flow control, Slow Start/AIMD, ALB vs NLB, ASG | [009](../01_Notes/009.%20The%20Transport%20Layer%20-%20Multiplexing,%20Ports,%20UDP%20and%20the%20TCP%20Connection.pdf) · [010](../01_Notes/010.%20Reliable%20Data%20Transfer%20and%20TCP%20Flow%20Control.pdf) · [011-012](../01_Notes/011-012.%20TCP%20Congestion%20Control%20Algorithms.pdf) |
| **4. Network Layer: Addressing** | 7–8 | IPv4, classful vs CIDR, RFC 1918 private IPs, AWS subnetting (-5 IPs), NAT/PAT, DHCP, VPC route tables/IGW/NAT GW, ICMP, IPv6 | [013](../01_Notes/013.%20Addressing%20the%20World%20-%20IPv4,%20Classful%20History%20and%20CIDR.pdf) · [014](../01_Notes/014.%20Subnetting%20in%20Practice%20and%20Designing%20an%20AWS%20VPC.pdf) · [015](../01_Notes/015.%20NAT,%20PAT,%20DHCP%20and%20VPC%20Routing.pdf) · [016](../01_Notes/016.%20Diagnostics%20with%20ICMP%20and%20the%20Move%20to%20IPv6.pdf) |
| **5. Routing & Network Security** | 9–10 | Link-state (Dijkstra), Distance-vector (Bellman-Ford), RIP/OSPF/BGP, stateful vs stateless firewalls, SG vs NACL, MITM/DNS/DDoS, VPN, WAF/Shield/ACM/Flow Logs | [019 (Lec 17)](../01_Notes/019.%20Link-State%20and%20Distance-Vector%20Routing%20-%20Dijkstra%20and%20Bellman-Ford.pdf) · [020 (Lec 18)](../01_Notes/020.%20Routing%20Protocols%20in%20the%20Wild%20-%20RIP,%20OSPF,%20BGP%20and%20AWS%20Route%20Tables.pdf) · [021 (Lec 19)](../01_Notes/021.%20Network%20Security%20I%20-%20Firewalls,%20Security%20Groups%20and%20NACLs.pdf) · [022 (Lec 20)](../01_Notes/022.%20Network%20Security%20II%20-%20Attacks,%20VPNs%20and%20Cloud%20Defences.pdf) |
| **6. Link, Physical & Cloud at Scale** | 11–12 | MAC, ARP, Ethernet switches, CSMA/CD, WiFi 802.11, CSMA/CA, WPA2/3, checksum/CRC, media/encoding, Shannon limit, VPC Peering, TGW, VPC Endpoints, Direct Connect, CloudFront | [023-024 (Lec 21)](../01_Notes/023-024.%20The%20Data%20Link%20Layer%20-%20MAC%20Addresses,%20ARP%20and%20Ethernet.pdf) · [025 (Lec 22)](../01_Notes/025.%20WiFi,%20CSMA-CA%20and%20Detecting%20Bit%20Errors.pdf) · [026 (Lec 23)](../01_Notes/026.%20The%20Physical%20Layer%20-%20Transmission%20Media,%20Encoding%20and%20the%20Shannon%20Limit.pdf) · [027 (Lec 24)](../01_Notes/027.%20Cloud%20at%20Scale%20-%20Peering,%20Transit%20Gateway,%20Endpoints,%20Direct%20Connect%20and%20CloudFront.pdf) |

---

## 4. Unit-by-Unit Essential Concepts & Formulas

### Unit 1: How the Internet Works
- **Packet Switching vs. Circuit Switching:**
  - *Circuit Switching:* Dedicated end-to-end reservation before data flows; predictable delay; wastes bandwidth during idle gaps.
  - *Packet Switching:* Statistical multiplexing on shared links; store-and-forward; efficient for bursty traffic, but buffers can queue (queuing delay) or overflow (**tail-drop packet loss**).
- **Four Sources of Nodal Delay:**
  $$d_{\text{nodal}} = d_{\text{proc}} + d_{\text{queue}} + d_{\text{trans}} + d_{\text{prop}}$$
  - **Transmission Delay ("toll-booth time"):** $d_{\text{trans}} = \frac{L}{R}$ ($L$ = packet length in **bits**, $R$ = link bandwidth in **bps**).
  - **Propagation Delay ("highway travel time"):** $d_{\text{prop}} = \frac{d}{s}$ ($d$ = physical distance in meters, $s \approx 2\times 10^8\text{ m/s}$ in fibre/copper).
- **Bottleneck Throughput:** End-to-end throughput across $N$ links in series is $\min(R_1, R_2, \dots, R_N)$.
- **Devices & Layers:**
  - **Hub / Repeater (Layer 1):** Broadcasts electrical signals out all other ports; single collision domain.
  - **Switch (Layer 2):** Learns `(Src MAC -> Port)` dynamically; forwards known unicasts out one port, floods unknown unicasts & broadcasts; breaks collision domains per port.
  - **Router (Layer 3):** Inspects destination IP, performs Longest Prefix Match, decrements TTL, rewrites Layer-2 MAC headers at each hop; breaks broadcast domains.

### Unit 2: Application Layer
- **HTTP Evolution:**
  - **HTTP/1.1:** Persistent TCP connections (`Keep-Alive`), sequential requests or 6 parallel TCP connections; HoL blocking at application layer.
  - **HTTP/2:** Binary framing + **stream multiplexing** over **one** TCP connection; still vulnerable to **TCP-level HoL blocking** on packet loss.
  - **HTTP/3:** Runs over **QUIC (UDP)** with built-in TLS 1.3 and per-stream loss recovery (eliminates TCP HoL blocking).
- **Caching & Revalidation:** Client sends `If-None-Match: "<etag>"` → Server returns **`304 Not Modified`** (empty body) if unchanged, or **`200 OK`** with new `ETag` and body if changed.
- **HTTPS / TLS:** Provides confidentiality (symmetric session encryption), integrity (AEAD/MAC), and authentication (CA-signed X.509 certificate). In Wireshark without keys, HTTP headers/body are opaque, while **IP/TCP headers**, **`ClientHello` SNI** (hostname), and TLS 1.2 certificate fields remain visible.
- **DNS & Route 53:** Hierarchy `Client -> Recursive Resolver -> Root (.) -> TLD (.com/.edu) -> Authoritative`. Key records: `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail), `NS` (nameserver).
- **Email:** **SMTP** (push, TCP 25/587), **POP3** (pull/download, TCP 110/995), **IMAP** (server-synced folders across devices, TCP 143/993).

### Unit 3: Transport Layer
- **Multiplexing & Sockets:** TCP connection 4-tuple = `(Src IP, Src Port, Dst IP, Dst Port)`. UDP demultiplexes by `(Dst IP, Dst Port)`.
- **UDP vs. TCP:** UDP is connectionless, low-overhead, unordered (DNS, QUIC, VoIP, live video). TCP is connection-oriented (3-way handshake `SYN / SYN-ACK / ACK`, 4-way teardown `FIN / ACK`), reliable, ordered, with flow and congestion control.
- **Go-Back-N (GBN) vs. Selective Repeat (SR):**
  - *GBN:* Cumulative ACKs; receiver discards out-of-order packets; timeout resends the entire unACKed window.
  - *SR:* Individual ACKs; receiver buffers out-of-order packets within window; timeout resends only the missing packet.
- **Flow Control vs. Congestion Control:**
  - **Flow Control (`rwnd`):** Protects the **receiver's buffer**. $\text{BytesInFlight} \le \min(\text{cwnd}, \text{rwnd})$. Zero-window (`rwnd = 0`) triggers sender's **persist timer** + **Zero-Window Probes (ZWP)**.
  - **Congestion Control (`cwnd`):** Protects **network routers/links**.
    - **Slow Start:** `cwnd` starts at `1 MSS` and **doubles every RTT** (`+1 MSS` per ACK) until `cwnd >= ssthresh`.
    - **Congestion Avoidance (AIMD):** `cwnd` increases linearly by **`+1 MSS` per RTT**.
    - **On 3 Duplicate ACKs (Fast Retransmit + Fast Recovery):** `ssthresh = cwnd / 2`, `cwnd = ssthresh` (mild loss signal → skip Slow Start).
    - **On Timeout (Severe Congestion):** `ssthresh = cwnd / 2`, `cwnd = 1 MSS` (re-enter Slow Start).
- **AWS Load Balancing:**
  - **ALB (Layer 7):** Inspects HTTP/HTTPS path (`/api/*`, `/images/*`), host headers, cookies; terminates TLS via **ACM**.
  - **NLB (Layer 4):** Routes TCP/UDP connections at ultra-low latency with static IP/EIP preservation; does not inspect HTTP paths.
  - Unhealthy targets failing health checks are removed from target group rotation; Auto Scaling Groups scale capacity across multiple AZs.

### Unit 4: Network Layer — Addressing & VPC Routing
- **Private IPv4 Ranges (RFC 1918):** `10.0.0.0/8`, `172.16.0.0/12` (`172.16.0.0`–`172.31.255.255`), `192.168.0.0/16`.
- **CIDR & AWS Subnetting:**
  - Total addresses in `/n` = $2^{32-n}$.
  - Standard RFC usable hosts = $2^{32-n} - 2$ (excludes network ID & broadcast).
  - **AWS VPC usable hosts = $2^{32-n} - 5$** (reserves `.0` network, `.1` VPC router, `.2` DNS, `.3` future use, last IP broadcast).
- **Public vs. Private Subnet in AWS:**
  - *Public Subnet:* Route Table has `0.0.0.0/0 -> igw-xxx` (Internet Gateway).
  - *Private Subnet:* No route to IGW; outbound Internet uses `0.0.0.0/0 -> nat-gw-xxx` (NAT Gateway placed inside a public subnet).
- **NAT/PAT & DHCP:**
  - **PAT** maps `(Private IP, Private Port) <-> (Public IP, Translated Port)`.
  - **DHCP DORA:** `Discover -> Offer -> Request -> Ack` (UDP ports 67/68).
- **ICMP & IPv6:**
  - `ping`: ICMP Echo Request (Type 8) / Echo Reply (Type 0).
  - `traceroute`: Increments IP TTL `1, 2, ...`; routers dropping at `TTL=0` reply with **ICMP Time Exceeded (Type 11)**.
  - **IPv6:** 128-bit addresses (hex colon-separated, zero-compression `::`), fixed 40-byte header, no header checksum, no fragmentation at routers, SLAAC/NDP instead of ARP.

### Unit 5: Routing & Network Security
- **Link-State (Dijkstra / OSPF):** Every router floods Link-State Advertisements (LSAs) to build an identical full topology graph, then runs **Dijkstra** locally. Fast convergence; higher memory/CPU.
- **Distance-Vector (Bellman-Ford / RIP):** Routers share only their distance vectors with direct neighbours:
  $$D_x(y) = \min_{v \in N(x)} \big[c(x,v) + D_v(y)\big]$$
  Susceptible to **Count-to-Infinity** loops on link failure; mitigated by **Split Horizon** & **Poisoned Reverse** ($\infty$).
- **Protocols:** **RIP** (DV, hop count max 15), **OSPF** (LS, link cost = ref BW / BW, intra-AS), **BGP** (Path-Vector, AS-PATH + policy routing, inter-AS).
- **Security Groups vs. NACLs (AWS):**

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Scope** | Instance / ENI level | Subnet boundary |
| **Statefulness** | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow return ephemeral ports `1024–65535`) |
| **Rules** | **Allow only** (all rules evaluated) | **Allow & Deny** (evaluated in ascending rule-number order) |

- **Attacks & Cloud Defences:** MITM (stopped by TLS + CA verification), DNS Spoofing (DNSSEC / DoH / DoT), DDoS (**AWS Shield** + CloudFront), Layer-7 SQLi/XSS (**AWS WAF**), Traffic auditing (**VPC Flow Logs**).

### Unit 6: Data Link, Physical & Cloud at Scale
- **MAC & ARP:** 48-bit flat Layer-2 MAC addresses operate per hop; 32-bit hierarchical IP operates end-to-end. ARP resolves local IP → MAC via broadcast request and unicast reply.
- **Ethernet vs. WiFi:**
  - **Ethernet:** Wired; CSMA/CD (or switched full-duplex).
  - **WiFi (802.11):** Wireless shared medium; **CSMA/CA** (DIFS + random backoff + link-layer ACK; optional **RTS/CTS** solves hidden terminal); **WPA3** (SAE) > WPA2.
- **Error Detection:**
  - *Parity:* Detects odd number of bit flips only.
  - *Checksum:* 1s-complement sum (used in IP/UDP/TCP).
  - *CRC:* Binary XOR polynomial division; append $r = \deg(G)$ zeros; receiver divides received codeword by $G$ and accepts iff remainder is all `0`s.
- **Physical Layer & Shannon Capacity:**
  - Media: Twisted pair (UTP), Coax, Optical Fibre (highest bandwidth, lowest attenuation, EMI-immune), Wireless RF.
  - Encoding: NRZ, **Manchester** (mid-bit transition for clock sync).
  - **Shannon–Hartley Limit:**
    $$C = B \log_2(1 + \text{SNR})$$
    *(Remember powers of 2: $2^4=16,\; 2^5=32,\; 2^6=64,\; 2^{10}=1024$!)*
- **Cloud at Scale (AWS):**
  - **VPC Peering:** 1-to-1 private link; **non-transitive**; full mesh needs $\frac{n(n-1)}{2}$ links.
  - **Transit Gateway (TGW):** Regional Layer-3 hub-and-spoke router connecting many VPCs + on-prem.
  - **VPC Endpoints:** Private AWS backbone access without IGW/NAT GW (**Gateway Endpoint** for S3/DynamoDB via route table; **Interface Endpoint / PrivateLink** ENI for other AWS services).
  - **Site-to-Site VPN vs. Direct Connect:** VPN = IPsec over public Internet; Direct Connect = dedicated private physical fibre.

---

## 5. Quick Port & Layer Reference

| Protocol | Layer | Transport & Port | Primary Role |
| :--- | :---: | :---: | :--- |
| **HTTP / HTTPS** | L7 | TCP 80 / TCP 443 *(HTTP/3: UDP 443)* | Web requests (`GET`/`POST`), TLS encryption |
| **DNS** | L7 | UDP 53 (queries) / TCP 53 (zone/large) | Domain name $\leftrightarrow$ IP resolution |
| **DHCP** | L7/L4 | UDP 67 (server) / UDP 68 (client) | Dynamic IP, subnet mask, gateway, DNS |
| **SMTP / IMAP / POP3** | L7 | TCP 25,587 / 143,993 / 110,995 | Email push (SMTP) & retrieval (IMAP/POP3) |
| **SSH / RDP** | L7 | TCP 22 / TCP 3389 | Remote terminal / desktop administration |
| **ICMP** | L3 | Encapsulated in IP (no port) | `ping` (Type 8/0), `traceroute` (Type 11) |
| **ARP** | L2/L3 | Ethernet frame `0x0806` (no IP/port) | Local IPv4 $\to$ 48-bit MAC resolution |
