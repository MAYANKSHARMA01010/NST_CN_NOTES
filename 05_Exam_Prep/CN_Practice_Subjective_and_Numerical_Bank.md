# Computer Networks End-Semester Subjective & Numerical Bank

**Course:** Computer Networks (`CSA01C3203` / `CSAI321`) · **Written Exam Section C Format (12-Mark Subjective & Numerical Problems)**  
*12 Subjective Diagram-Compulsory Questions (Q1–Q12) · 15 Calculator-Free Numericals Across All 5 Syllabus Categories (N1–N15) · Step-by-Step Answer Key*

> **Exam Rule Reminder:** Scientific calculators are **prohibited**. All numericals below are designed with clean powers of 2 and exact arithmetic. For every Section C question, **draw a clear, labelled diagram**, show intermediate working, and state any assumptions.

---

## Part I: Subjective & Diagram Questions (Q1–Q12, Units 1–6)

### Unit 1–2: Core, Layering, HTTP/TLS, DNS & CDN
- **Q1 (Packet vs. Circuit Switching & Nodal Delays):** Contrast packet switching and circuit switching across resource reservation, statistical multiplexing, bursty traffic efficiency, and delay predictability. Draw a two-hop path diagram marking all four components of nodal delay at a router.
- **Q2 (End-to-End Web Request Trace: DNS + TCP + TLS + HTTP + CDN):** A student opens `https://portal.college.edu/dashboard` from a laptop with empty DNS and ARP caches. Draw a labelled sequence/architecture diagram tracing every step from ARP for the default gateway, recursive/iterative DNS resolution (`Root → .edu TLD → Authoritative`), TCP 3-way handshake, TLS handshake (certificate verification + key exchange), to encrypted HTTP `GET`, and explain how CloudFront CDN changes the flow for `/static/logo.png`.
- **Q3 (HTTP/1.1 vs. HTTP/2 vs. HTTP/3 & Email Protocols):**
  - (a) Explain why HTTP/2 multiplexing over one TCP connection still suffers from TCP Head-of-Line (HoL) blocking and how HTTP/3 over QUIC solves it.
  - (b) Contrast SMTP (push), POP3 (download-and-delete/keep), and IMAP (synchronized server mailboxes) with a labelled mail-delivery diagram.

### Unit 3: Transport Layer, RDT, Congestion Control & AWS Load Balancing
- **Q4 (Go-Back-N vs. Selective Repeat):** Compare Go-Back-N and Selective Repeat across sender/receiver buffering, ACK semantics (cumulative vs. individual), and retransmission cost when 1 packet out of a 4-packet window is lost. Draw a timeline diagram for both protocols when Packet 2 is lost.
- **Q5 (TCP 3-Way Handshake, Teardown & Half-Open Protection):** Draw labelled sequence diagrams for TCP 3-way connection establishment (`SYN`, `SYN-ACK`, `ACK` with sequence numbers) and 4-way graceful teardown (`FIN`, `ACK`, `FIN`, `ACK`, `TIME_WAIT`), explaining why `TIME_WAIT` exists.
- **Q6 (Multi-AZ High Availability with Route 53, ALB, Target Groups & Auto Scaling):** Compare Application Load Balancer (Layer 7) vs. Network Load Balancer (Layer 4). Draw a Multi-AZ AWS architecture diagram showing `Route 53 -> ALB -> Target Groups -> EC2 Auto Scaling Group across AZ-a and AZ-b`, explaining health checks and instance failover.

### Unit 4: Network Layer — Addressing, VPC Subnets, NAT & ICMP
- **Q7 (AWS Public vs. Private Subnet Routing & NAT Gateway):** A VPC `10.50.0.0/16` contains a public subnet (`10.50.1.0/24`) hosting a Bastion/NAT Gateway and a private subnet (`10.50.2.0/24`) hosting an app server that must download OS patches from the Internet without accepting unsolicited inbound Internet traffic. Draw the complete VPC diagram showing the Route Tables for both subnets, the IGW, and the NAT Gateway, and trace an outbound packet with source/destination IP translation.
- **Q8 (DHCP DORA & ICMP Diagnostics):** Explain the 4-step DHCP DORA exchange (`Discover, Offer, Request, Ack`) and why broadcast addresses (`255.255.255.255`) are used initially. Then explain how `ping` (Echo Request/Reply) and `traceroute` (TTL expiry + ICMP Type 11) diagnose network reachability and hop-by-hop latency.

### Unit 5: Routing & Network Security
- **Q9 (Link-State vs. Distance-Vector & Count-to-Infinity):** Compare Link-State (OSPF / Dijkstra) and Distance-Vector (RIP / Bellman-Ford) across topology visibility, message flooding vs. neighbour gossip, convergence speed, and routing loops. Illustrate the **count-to-infinity** problem on a 3-router triangle/line (`A — B — C`) and explain how Split Horizon with Poisoned Reverse resolves it.
- **Q10 (RIP vs. OSPF vs. BGP):** Explain why RIP is restricted to small networks (hop count limit 15), how OSPF improves intra-AS routing using areas and bandwidth-based costs, and why BGP is used as the inter-AS protocol on the global Internet (AS-PATH, policy-based routing).
- **Q11 (Security Groups vs. NACLs & Defense-in-Depth on AWS):** Draw a 3-tier AWS VPC security architecture diagram protecting a web/API/DB stack using **AWS Shield + CloudFront + AWS WAF + ACM + Security Groups + NACLs + VPC Flow Logs**. Contrast stateful Security Groups vs. stateless NACLs with an explicit return-traffic example on ephemeral ports (`1024–65535`).

### Unit 6: Data Link, Physical & Cloud at Scale
- **Q12 (Cloud at Scale: VPC Peering vs. Transit Gateway vs. VPC Endpoints vs. Direct Connect):** An enterprise operates 6 VPCs in one region, stores private backups in Amazon S3, and runs latency-sensitive workloads connected to its on-premises data centre. Draw a clean architecture diagram replacing a full VPC peering mesh with **AWS Transit Gateway**, adding an **S3 Gateway Endpoint**, and using **AWS Direct Connect + VPN backup**, justifying each design choice.

---

## Part II: Calculator-Free Numericals (N1–N15, All 5 Syllabus Categories)

### Category 1: Transmission, Propagation Delay & Bottleneck Throughput
- **N1 (Single-Link & RTT Delay):** A host sends a $L = 1{,}000\text{-byte}$ packet over a $d = 2{,}000\text{ km}$ fibre link ($s = 2 \times 10^8\text{ m/s}$) with transmission rate $R = 8\text{ Mbps}$.
  1. Compute transmission delay $d_{\text{trans}} = L/R$ (in ms).
  2. Compute propagation delay $d_{\text{prop}} = d/s$ (in ms).
  3. If a 100-byte ACK returns along the same link (processing/queuing = 0), compute total round-trip time from first bit sent until ACK is completely received.
- **N2 (Multi-Link Bottleneck Throughput & Download Time):** Client connects to Server through 3 links in series: $R_1 = 100\text{ Mbps}$, $R_2 = 10\text{ Mbps}$, $R_3 = 50\text{ Mbps}$. A file of size $F = 25\text{ MB}$ ($1\text{ MB} = 8 \times 10^6\text{ bits}$) is transferred continuously.
  1. Identify the bottleneck link and maximum steady-state throughput.
  2. Compute the file transfer time (ignoring handshake/propagation delays).
- **N3 (Store-and-Forward Multi-Hop Delay):** A packet of size $L = 4{,}000\text{ bits}$ travels from Host A through 1 store-and-forward router to Host B across two identical links, each with $R = 2\text{ Mbps}$ and $d_{\text{prop}} = 5\text{ ms}$ (processing delay at router = $0.5\text{ ms}$, queuing delay = $0$). Compute total end-to-end delivery time.

### Category 2: CIDR Host Counts, Subnetting & AWS VPC Design
- **N4 (CIDR Block Analysis):** Given IPv4 CIDR `172.16.48.0/21`:
  1. Write the subnet mask in dotted-decimal notation.
  2. Find the network address, broadcast address, first usable host, last usable host, and total usable host count (standard RFC vs. AWS subnet).
- **N5 (Equal-Size Subnetting):** Split `192.168.100.0/24` into **4 equal subnets** (supporting at least 50 hosts each). For each subnet, state the CIDR prefix, network address, usable range, and broadcast address.
- **N6 (VLSM Subnetting for AWS VPC):** You are allocated `10.10.0.0/22` for an AWS VPC and need:
  - Subnet A (Public Web): needs **240** usable AWS IPs
  - Subnet B (Private App): needs **100** usable AWS IPs
  - Subnet C (Private DB): needs **25** usable AWS IPs
  Remembering AWS reserves **5 IPs** per subnet, allocate non-overlapping CIDR blocks from `10.10.0.0/22` (minimize wasted space) and show usable IP counts for each.

### Category 3: Dijkstra (Link-State) & Bellman-Ford (Distance-Vector) Tables
- **N7 (Dijkstra Shortest-Path Trace):** Consider undirected weighted graph with nodes `{A, B, C, D, E}` and edges:
  `A–B: 2`, `A–C: 5`, `B–C: 1`, `B–D: 4`, `C–D: 2`, `C–E: 6`, `D–E: 1`.
  Run Dijkstra's algorithm starting at source **`A`**. Show the step-by-step table (`Visited`, `D(B)`, `D(C)`, `D(D)`, `D(E)` with predecessors) and write `A`'s final routing table (`Destination | Next Hop | Cost`).
- **N8 (Distance-Vector / Bellman-Ford Update):** Node `X` has direct link costs to neighbours `Y` and `Z`: $c(X, Y) = 3$, $c(X, Z) = 7$. `X` receives the following distance vectors for destinations `{W, Y, Z}`:
  - From `Y`: $D_Y(W) = 6,\; D_Y(Y) = 0,\; D_Y(Z) = 2$
  - From `Z`: $D_Z(W) = 1,\; D_Z(Y) = 2,\; D_Z(Z) = 0$
  Compute `X`'s updated distance vector $D_X(W), D_X(Y), D_X(Z)$ and the next-hop neighbour for each destination.
- **N9 (Count-to-Infinity Trace):** Three routers `A — B — C` are in a line (`c(A,B)=1`, `c(B,C)=1`). Initially `D_B(C)=1` (via `C`) and `D_A(C)=2` (via `B`). Now link `B–C` fails ($c(B,C) = \infty$). Without Split Horizon, trace the next 4 synchronous Distance-Vector update rounds showing how `D_B(C)` and `D_A(C)` bounce upward.

### Category 4: Go-Back-N / Selective Repeat & TCP `cwnd` Evolution
- **N10 (GBN vs. Selective Repeat Sequence Trace):** Sender transmits frames `0..6` with window size $N = 4$. Frames `0, 1, 2, 3` are sent initially; Frame `1` is lost, while `0, 2, 3` arrive safely. Assuming cumulative ACKs in GBN and individual ACKs in SR, list exact ACKs returned and exact frames retransmitted in (a) Go-Back-N and (b) Selective Repeat.
- **N11 (TCP `cwnd` Evolution — Slow Start, AIMD & 3 Dup ACKs):** A TCP Reno connection starts with `cwnd = 1 MSS` and `ssthresh = 8 MSS`. No packet loss occurs during RTTs 1 through 5. During **RTT 6**, the sender detects **3 duplicate ACKs**. Then RTTs 7 and 8 succeed without loss. Trace `cwnd`, `ssthresh`, and phase (`Slow Start`, `Congestion Avoidance`, `Fast Recovery`) at the start of RTTs 1 through 9.
- **N12 (TCP `cwnd` Evolution — Timeout vs. Fast Recovery):** Continuing from `cwnd = 12 MSS`, `ssthresh = 16 MSS` in Congestion Avoidance: what are `cwnd` and `ssthresh` immediately after (a) a **retransmission timeout**, vs. (b) **3 duplicate ACKs**? How many RTTs does each case take to climb back to `cwnd = 8 MSS` (assuming no further loss)?

### Category 5: CRC Remainder & Shannon Capacity
- **N13 (CRC Generation & Verification):** Given data message $M = 110101$ and generator $G = 1011$ (degree 3):
  1. Compute the 3-bit CRC remainder $R$ by binary XOR division.
  2. Write the complete transmitted codeword $T = M \Vert R$.
  3. Verify that dividing $T$ by $G$ yields remainder `000`.
- **N14 (CRC Error Detection):** Using generator $G = 1001$, a receiver receives the 9-bit frame `101110111`. Perform XOR division to determine whether the frame is accepted or rejected as corrupted.
- **N15 (Shannon–Hartley Capacity — Calculator-Free):**
  1. A voice-grade channel has bandwidth $B = 3\text{ kHz}$ and signal-to-noise ratio $\text{SNR} = 1{,}023$. Compute maximum error-free bit rate $C$ in bps.
  2. A wireless link has $B = 20\text{ MHz}$ and $\text{SNR} = 63$. Compute $C$ in Mbps.
  3. What linear $\text{SNR}$ is needed to achieve $C = 30\text{ Mbps}$ over a $B = 6\text{ MHz}$ channel?

---

## Step-by-Step Answer Key

### Part I: Subjective Outlines (Key Grading Points)
- **Q1:** Circuit switching reserves fixed end-to-end resources (call setup, idle waste during silence, deterministic delay). Packet switching uses statistical multiplexing (no reservation, efficient for bursts, queues + tail drop). Delays: $d_{\text{nodal}} = d_{\text{proc}} + d_{\text{queue}} + d_{\text{trans}} + d_{\text{prop}}$.
- **Q2:** ARP for gateway MAC → DNS (`Resolver -> Root -> .edu TLD -> Authoritative`) → TCP 3-way handshake (`SYN, SYN-ACK, ACK`) → TLS handshake (`ClientHello` w/ SNI, `ServerHello + Cert`, CA check, key exchange) → Encrypted `HTTP GET` → CloudFront caches `/static/logo.png` at edge POPs, cutting RTT and origin hits.
- **Q3:** (a) HTTP/2 shares one TCP byte stream so 1 dropped TCP segment stalls all streams; HTTP/3 uses QUIC (UDP) so each stream recovers independently. (b) MUA → SMTP (`25/587`) → Sender MTA → SMTP → Receiver MTA → IMAP (`143/993`, syncs folders across devices) or POP3 (`110/995`, downloads locally).
- **Q4:** GBN discards out-of-order packets and resends entire window from lost packet; SR buffers out-of-order packets within window and resends only the missing packet.
- **Q5:** 3-way handshake synchronizes ISNs; 4-way teardown closes each direction independently (`FIN/ACK` each way); `TIME_WAIT` ($2\text{ MSL}$) ensures final `ACK` loss can be handled and prevents delayed stale segments from corrupting a reused 4-tuple.
- **Q6:** ALB (Layer 7 HTTP path/host routing, TLS termination) vs NLB (Layer 4 ultra-low-latency TCP/UDP). Multi-AZ diagram: Route 53 → ALB across AZ-a/AZ-b → Target Group health checks → Auto Scaling Group EC2s.
- **Q7:** Public subnet Route Table: `10.50.0.0/16 -> local`, `0.0.0.0/0 -> igw-xxx`. Private subnet Route Table: `10.50.0.0/16 -> local`, `0.0.0.0/0 -> nat-gw-xxx`. NAT Gateway sits in the public subnet with an Elastic IP and translates private `src IP:port` → `EIP:translated_port`.
- **Q8:** DHCP DORA: Discover (`255.255.255.255` broadcast) → Offer → Request → Ack. `ping` uses ICMP Type 8/0 (Echo Request/Reply); `traceroute` uses TTL = `1, 2, 3...` triggering ICMP Type 11 (Time Exceeded).
- **Q9:** Link-state (OSPF) floods full topology and runs Dijkstra locally (fast convergence, loop-free once LSDB synced). Distance-vector (RIP) shares distance vectors with neighbours (slow convergence, count-to-infinity). Split Horizon + Poisoned Reverse stops 2-hop ping-pong loops.
- **Q10:** RIP max hop 15 limits network size; OSPF uses Areas + bandwidth-derived costs; BGP uses AS-PATH + routing policy across Autonomous Systems.
- **Q11:** Edge: Route 53 + CloudFront + Shield + WAF; ALB w/ ACM cert; SG (stateful, Allow-only, auto-allows return traffic) vs NACL (stateless, numbered Allow/Deny, MUST explicitly allow outbound/inbound ephemeral ports `1024–65535`); Flow Logs capture 5-tuple metadata.
- **Q12:** Transit Gateway (hub-and-spoke replaces $6\times 5/2 = 15$ peering links) + S3 Gateway Endpoint (private AWS backbone, no NAT GW charges) + Direct Connect (dedicated fibre) with Site-to-Site VPN failover.

---

### Part II: Numerical Worked Solutions (N1–N15)

- **N1:**
  1. $L = 1{,}000 \times 8 = 8{,}000\text{ bits}$; $d_{\text{trans}} = \frac{8{,}000}{8 \times 10^6} = 10^{-3}\text{ s} = \mathbf{1\text{ ms}}$.
  2. $d_{\text{prop}} = \frac{2 \times 10^6\text{ m}}{2 \times 10^8\text{ m/s}} = 10^{-2}\text{ s} = \mathbf{10\text{ ms}}$.
  3. ACK transmission delay: $\frac{100 \times 8}{8 \times 10^6} = 0.1\text{ ms}$. Total = $(1 + 10) + (0.1 + 10) = \mathbf{21.1\text{ ms}}$.

- **N2:**
  1. Bottleneck link = $R_2 = \mathbf{10\text{ Mbps}}$ ($\min(100, 10, 50) = 10\text{ Mbps}$).
  2. $F = 25 \times 8 \times 10^6 = 200\text{ Mbits}$. Time = $\frac{200\text{ Mb}}{10\text{ Mbps}} = \mathbf{20\text{ s}}$.

- **N3:**
  - $d_{\text{trans}}$ per link = $\frac{4{,}000}{2 \times 10^6} = 2\text{ ms}$.
  - Store-and-forward sends packet over Link 1 ($2 + 5 = 7\text{ ms}$), processes at router ($0.5\text{ ms}$), then sends over Link 2 ($2 + 5 = 7\text{ ms}$).
  - Total = $7 + 0.5 + 7 = \mathbf{14.5\text{ ms}}$.

- **N4 (`172.16.48.0/21`):**
  1. `/21` = `11111111.11111111.11111000.00000000` = **`255.255.248.0`**.
  2. Block size in 3rd octet = $256 - 248 = 8$. `48` is a multiple of 8 (`48..55`).
     - Network: **`172.16.48.0`**
     - Broadcast: **`172.16.55.255`**
     - First usable: **`172.16.48.1`**, Last usable: **`172.16.55.254`**
     - Total IPs = $2^{32-21} = 2^{11} = 2{,}048$. Standard usable = $2{,}048 - 2 = \mathbf{2{,}046}$; AWS usable = $2{,}048 - 5 = \mathbf{2{,}043}$.

- **N5 (`192.168.100.0/24` → 4 subnets):**
  - Borrow 2 bits → `/26` (`255.255.255.192`, block size $64$, $64 - 2 = 62 \ge 50$ hosts each):
    1. `192.168.100.0/26` | Usable: `.1–.62` | Broadcast: `.63`
    2. `192.168.100.64/26` | Usable: `.65–.126` | Broadcast: `.127`
    3. `192.168.100.128/26` | Usable: `.129–.190` | Broadcast: `.191`
    4. `192.168.100.192/26` | Usable: `.193–.254` | Broadcast: `.255`

- **N6 (VLSM from `10.10.0.0/22`, total 1024 IPs `10.10.0.0`–`10.10.3.255`):**
  - Allocate largest requirement first:
    - **Subnet A (needs 240 AWS IPs → need $\ge 245$ total):** `/24` gives $256 - 5 = \mathbf{251}$ usable AWS IPs → **`10.10.0.0/24`** (`10.10.0.0`–`10.10.0.255`).
    - **Subnet B (needs 100 AWS IPs → need $\ge 105$ total):** `/25` gives $128 - 5 = \mathbf{123}$ usable AWS IPs → **`10.10.1.0/25`** (`10.10.1.0`–`10.10.1.127`).
    - **Subnet C (needs 25 AWS IPs → need $\ge 30$ total):** `/27` gives $32 - 5 = \mathbf{27}$ usable AWS IPs → **`10.10.1.128/27`** (`10.10.1.128`–`10.10.1.159`).

- **N7 (Dijkstra from `A`):**
  - Init: `Visited = {A}`, `D = {A:0, B:2(A), C:5(A), D:∞, E:∞}`.
  - Pick `B` (2): relax `C` = $\min(5, 2+1)=3(B)$, `D` = $2+4=6(B)$. `Visited = {A,B}`.
  - Pick `C` (3): relax `D` = $\min(6, 3+2)=5(B)$, `E` = $3+6=9(B)$. `Visited = {A,B,C}`.
  - Pick `D` (5): relax `E` = $\min(9, 5+1)=6(B)$. `Visited = {A,B,C,D}`.
  - Pick `E` (6): done.
  - **`A`'s Routing Table:** `B → next hop B (cost 2)`, `C → next hop B (cost 3)`, `D → next hop B (cost 5)`, `E → next hop B (cost 6)`.

- **N8 (Bellman-Ford at `X`):**
  - $D_X(W) = \min(c(X,Y)+D_Y(W),\; c(X,Z)+D_Z(W)) = \min(3+6,\; 7+1) = \min(9, 8) = \mathbf{8}$ via **`Z`**.
  - $D_X(Y) = \min(3+0,\; 7+2) = \mathbf{3}$ via **`Y`**.
  - $D_X(Z) = \min(3+2,\; 7+0) = \mathbf{5}$ via **`Y`**.

- **N9 (Count-to-Infinity):**
  - Initially: $D_B(C)=1$, $D_A(C)=2$. Link `B–C` fails:
  - Round 1: `B` sees `A` advertises $D_A(C)=2$, so `B` updates $D_B(C) = 1 + 2 = 3$ (via `A`).
  - Round 2: `A` hears `B` now has $D_B(C)=3$, so `A` updates $D_A(C) = 1 + 3 = 4$.
  - Round 3: `B` updates $D_B(C) = 1 + 4 = 5$.
  - Round 4: `A` updates $D_A(C) = 1 + 5 = 6$ (counts upward toward $\infty$).

- **N10 (GBN vs. SR):**
  - **(a) Go-Back-N:** Receiver receives `0` → sends `ACK 0`. Receiver discards out-of-order `2` and `3`, repeating `ACK 0` for each. Sender times out on `1` (or exhausts window) and retransmits **`1, 2, 3`** (entire window from `1`).
  - **(b) Selective Repeat:** Receiver sends `ACK 0`; buffers `2` and `3` and sends `ACK 2` and `ACK 3`. On timeout for `1`, sender retransmits **only frame `1`**.

- **N11 (TCP Reno `cwnd` trace, initial `ssthresh = 8`):**
  - RTT 1: `cwnd = 1` (Slow Start)
  - RTT 2: `cwnd = 2` (Slow Start)
  - RTT 3: `cwnd = 4` (Slow Start)
  - RTT 4: `cwnd = 8` (hits `ssthresh = 8`, transitions to **Congestion Avoidance**)
  - RTT 5: `cwnd = 9` (AIMD `+1`)
  - RTT 6: `cwnd = 10` → **3 duplicate ACKs occur** during RTT 6!
  - RTT 7 (Fast Retransmit/Recovery): `ssthresh = 10 / 2 = 5`, `cwnd = 5` (Congestion Avoidance after recovery).
  - RTT 8: `cwnd = 6`
  - RTT 9: `cwnd = 7`

- **N12 (`cwnd = 12`, `ssthresh = 16`):**
  - **(a) Timeout:** `ssthresh = 12 / 2 = 6 MSS`, `cwnd = 1 MSS`.
    - Slow Start: `1 -> 2 -> 4 -> 6` (hits `ssthresh = 6` in 3 RTTs, wait: $1\to 2$ (1), $2\to 4$ (2), $4\to 6$ capped at `ssthresh` (3)), then AIMD `6 -> 7 -> 8` (2 more RTTs) = **5 RTTs** (or 4 RTTs if Slow Start overshoots directly `4 -> 8`? In standard TCP, Slow Start stops at `ssthresh = 6`, so 3 RTTs to reach 6, then 2 AIMD RTTs to reach 8 → **5 RTTs**).
  - **(b) 3 Duplicate ACKs:** `ssthresh = 12 / 2 = 6 MSS`, `cwnd = 6 MSS`.
    - AIMD (`+1` per RTT): `6 -> 7 -> 8` → **2 RTTs**.

- **N13 (CRC, $M = 110101$, $G = 1011$):**
  1. Append 3 zeros: `110101000`. XOR-divide by `1011`:
     - `1101 ^ 1011 = 0110` → bring down `1`: `1101`
     - `1101 ^ 1011 = 0110` → bring down `0`: `1100`
     - `1100 ^ 1011 = 0111` → bring down `0`: `1110`
     - `1110 ^ 1011 = 0101` → bring down `0`: `1010`
     - `1010 ^ 1011 = 0001` → remainder is **`001`**.
  2. Transmitted codeword $T = \mathbf{110101001}$.
  3. Dividing `110101001` by `1011` replaces the final `000` steps with `001 ^ 001` → remainder **`000`** (no error).

- **N14 (CRC Verify, `101110111` with $G = 1001$):**
  - `1011 ^ 1001 = 0010` → bring down `10`: `1010 ^ 1001 = 0011` → bring down `11`: `1111 ^ 1001 = 0110` → bring down `1`: `1101 ^ 1001 = 0100` → remainder = **`100` $\neq 000$**.
  - **Rejected (error detected)**! *(Compare Lecture 22 p.15: valid frame for `101110` with `1001` has remainder `011`, i.e., `101110011`.)*

- **N15 (Shannon–Hartley):**
  1. $C = 3{,}000 \times \log_2(1 + 1{,}023) = 3{,}000 \times \log_2(1024) = 3{,}000 \times 10 = \mathbf{30{,}000\text{ bps} = 30\text{ kbps}}$.
  2. $C = 20 \times \log_2(1 + 63) = 20 \times \log_2(64) = 20 \times 6 = \mathbf{120\text{ Mbps}}$.
  3. $30 = 6 \log_2(1 + \text{SNR}) \implies \log_2(1 + \text{SNR}) = 5 \implies 1 + \text{SNR} = 2^5 = 32 \implies \text{SNR} = \mathbf{31}$.
