# Computer Networks Course Repository

This repository contains all organized lecture notes, end-semester syllabus and study guides, past contest/mid-semester archives, and practice question banks for the **Computer Networks Course (`CSAI321` / `CSA01C3203`, Semester 5)**.

All materials are categorized into dedicated folders and cross-referenced unit-by-unit (`Units 1–6`, covering the 24-lecture syllabus across `Weeks 1–12`), aligned with the structure of the companion **AML** (`NST_AML_Notes`) and **DL** (`NST_DL_Notes`) course repositories. The course portal has **27 recorded lecture entries**; their numbering differs from the lecture numbers printed inside some PDFs.

---

### Directory Structure

```text
CN/
├── .gitignore                                         # Git exclusion rules (.DS_Store, venv, lock files, tmp)
├── README.md                                          # Master course documentation & unit-by-unit guide
├── 01_Notes/                                          # All 23 unique posted PDFs (portal entries 1–27)
│   ├── 001. Computer Networks - Introduction.pdf
│   ├── 002. Moving Data Through the Core.pdf
│   ├── 003. OSI and TCP-IP Models.pdf
│   ├── 004. Networking Devices, Topologies and the Cloud Network.pdf
│   ├── 005. Application Layer - Architecture, Protocols and APIs.pdf
│   ├── 006. HTTPS and the TLS Handshake - Securing the Web.pdf
│   ├── 007. Email Protocols, CDNs and Caching.pdf
│   ├── 008. DNS - The Internet Phone Book and AWS Route 53.pdf
│   ├── 009. The Transport Layer - Multiplexing, Ports, UDP and the TCP Connection.pdf
│   ├── 010. Reliable Data Transfer and TCP Flow Control.pdf
│   ├── 011-012. TCP Congestion Control Algorithms.pdf
│   ├── 013. Addressing the World - IPv4, Classful History and CIDR.pdf
│   ├── 014. Subnetting in Practice and Designing an AWS VPC.pdf
│   ├── 015. NAT, PAT, DHCP and VPC Routing.pdf
│   ├── 016. Diagnostics with ICMP and the Move to IPv6.pdf
│   ├── 019. Link-State and Distance-Vector Routing - Dijkstra and Bellman-Ford.pdf
│   ├── 020. Routing Protocols in the Wild - RIP, OSPF, BGP and AWS Route Tables.pdf
│   ├── 021. Network Security I - Firewalls, Security Groups and NACLs.pdf
│   ├── 022. Network Security II - Attacks, VPNs and Cloud Defences.pdf
│   ├── 023-024. The Data Link Layer - MAC Addresses, ARP and Ethernet.pdf
│   ├── 025. WiFi, CSMA-CA and Detecting Bit Errors.pdf
│   ├── 026. The Physical Layer - Transmission Media, Encoding and the Shannon Limit.pdf
│   └── 027. Cloud at Scale - Peering, Transit Gateway, Endpoints, Direct Connect and CloudFront.pdf
├── 05_Exam_Prep/                                      # Syllabus, Sample Papers, Practice Banks & Past Assessments
│   ├── endsem.txt                                     # Official End-Sem pattern, rules & syllabus breakdown
│   ├── CN_EndSem_Syllabus.pdf                         # Official End-Semester Exam Syllabus (25 Nov 2026)
│   ├── CN_Sample_Practice_Paper.docx                  # Official 100-mark End-Term Practice Paper
│   ├── CN_Sample_Paper_Solutions_Q1_to_Q3.pdf         # Illustrated solutions PDF (Sections A, B & C Q1–Q3)
│   ├── CN_Sample_Paper_Complete_Solutions.md          # Complete solutions for all sections (including Q4–Q6)
│   ├── CN_Practice_Objective_Bank.md                  # Practice MCQs, Matching, Fill-in-the-blanks & T/F + Key
│   ├── CN_Practice_Subjective_and_Numerical_Bank.md   # 12 Diagram Subjective Qs + 15 Calculator-Free Numericals
│   └── Past_Assessments/                              # Past Contest 1, Re-Contest, Mid-Sem & Subjective Archive
│       ├── All_Subjective_Questions.pdf               # Complete archive of all 9 past subjective questions
│       ├── Contest_01_MCQ.pdf                         # Contest 1 MCQ Assessment (Sep 4, 2026)
│       ├── Contest_01_Bonus.pdf                       # Contest 1 Bonus Question & Answer Key
│       ├── Contest_01_Re_Comprehension.pdf            # Re-Contest Comprehension Assessment (Sep 15, 2026)
│       ├── Contest_01_Re_Bonus.pdf                    # Re-Contest Bonus Question & Visual Mapping
│       └── Mid_Sem_2026_Quiz_Solutions.pdf            # Mid-Semester 2026 Quiz Archive & Explanations (Oct 13)
└── docs/                                              # Master End-Semester study guide & formula sheets
    └── 00_CN_EndSem_Master_Study_Guide.md             # Complete Units 1–6 study guide, formulas & port/AWS tables
```

---

## Lecture PDF Coverage

Verified against all **27 CN course portal lecture pages on 10 December 2026**. All **25 posted PDF attachments** are already saved in `01_Notes/` and match the downloaded originals byte-for-byte (SHA-256). These attachments contain **23 unique PDFs**; no downloadable lecture PDF is missing.

| Portal lecture entries | PDF availability / storage |
| :--- | :--- |
| 1–10, 13–16, 19–22, 25–27 | Each posted PDF is saved under its corresponding numbered filename in `01_Notes/`. |
| 11 and 12 | Identical attachments, saved once as `011-012. TCP Congestion Control Algorithms.pdf`. |
| 17 and 18 | Portal explicitly shows **“Instructor notes not available”** for both entries. No PDF is posted to download. |
| 23 and 24 | Identical attachments, saved once as `023-024. The Data Link Layer - MAC Addresses, ARP and Ethernet.pdf`. |

The filename prefixes follow **portal entry numbers**, while the unit tables below follow the syllabus and PDF content. Some portal recording titles also differ from their attached PDF topics. The gaps at `017` and `018` therefore do not indicate missing downloads.

See the [lecture PDF manifest](docs/CN_Lecture_PDF_Manifest.json) for every lecture page, source PDF URL, local filename, page count, size and SHA-256 checksum. Availability is a snapshot of the verification date; future portal uploads require another check.

---

## Course Module Map

### Unit 1: How the Internet Works (Weeks 1–2)
*Network edge, access networks, and network core; packet switching vs. circuit switching; nodal delays ($d_{\text{proc}}, d_{\text{queue}}, d_{\text{trans}}, d_{\text{prop}}$), packet loss, and bottleneck throughput; OSI vs. TCP/IP models and encapsulation; hubs, switches, routers, topologies, and AWS Regions, AZs, and VPCs.*

| Category | File | Description |
| :--- | :--- | :--- |
| **Notes (Slides)** | [001. Computer Networks - Introduction.pdf](01_Notes/001.%20Computer%20Networks%20-%20Introduction.pdf) | Course introduction, Internet structure (edge, access, core), and cloud foundations (27 pages) |
| **Notes (Slides)** | [002. Moving Data Through the Core.pdf](01_Notes/002.%20Moving%20Data%20Through%20the%20Core.pdf) | Circuit vs. packet switching, 4 sources of delay ($L/R$, $d/s$), loss, and bottleneck throughput (24 pages) |
| **Notes (Guide)** | [003. OSI and TCP-IP Models.pdf](01_Notes/003.%20OSI%20and%20TCP-IP%20Models.pdf) | Post-lecture notes: 7-layer OSI model, 5/4-layer TCP/IP stack, and encapsulation/decapsulation (6 pages) |
| **Notes (Guide)** | [004. Networking Devices, Topologies and the Cloud Network.pdf](01_Notes/004.%20Networking%20Devices,%20Topologies%20and%20the%20Cloud%20Network.pdf) | Hubs, switches, routers, LAN topologies, and AWS Regions, Availability Zones & VPCs (6 pages) |

---

### Unit 2: Application Layer (Weeks 3–4)
*Client–server vs. P2P architectures; HTTP/1.1, HTTP/2 multiplexing, HTTP/3 (QUIC), and REST APIs; HTTPS, cryptography goals, TLS handshake, CA trust chains, and AWS Certificate Manager (ACM); SMTP, POP3, IMAP, web caching (`ETag`/`304`), CDNs (CloudFront); DNS hierarchy and AWS Route 53.*

| Category | File | Description |
| :--- | :--- | :--- |
| **Notes (Slides)** | [005. Application Layer - Architecture, Protocols and APIs.pdf](01_Notes/005.%20Application%20Layer%20-%20Architecture,%20Protocols%20and%20APIs.pdf) | Client-server vs. P2P, HTTP/1.1–3, persistent connections, REST APIs, and status codes (44 pages) |
| **Notes (Slides)** | [006. HTTPS and the TLS Handshake - Securing the Web.pdf](01_Notes/006.%20HTTPS%20and%20the%20TLS%20Handshake%20-%20Securing%20the%20Web.pdf) | Confidentiality/integrity/authentication, symmetric vs. asymmetric crypto, CAs, TLS handshake & ACM (29 pages) |
| **Notes (Slides)** | [007. Email Protocols, CDNs and Caching.pdf](01_Notes/007.%20Email%20Protocols,%20CDNs%20and%20Caching.pdf) | SMTP, POP3, IMAP, browser/proxy caching (`ETag`, `Cache-Control`), and CDNs / CloudFront (31 pages) |
| **Notes (Slides)** | [008. DNS - The Internet Phone Book and AWS Route 53.pdf](01_Notes/008.%20DNS%20-%20The%20Internet%20Phone%20Book%20and%20AWS%20Route%2053.pdf) | DNS hierarchy, recursive/iterative queries, record types (`A`, `AAAA`, `CNAME`, `MX`, `NS`) & Route 53 (135 pages) |

---

### Unit 3: Transport Layer (Weeks 5–6)
*Process-to-process multiplexing/demultiplexing, ports and 4-tuple sockets; UDP vs. TCP; TCP 3-way handshake and graceful teardown; Reliable Data Transfer (Go-Back-N, Selective Repeat) and TCP Flow Control (`rwnd`); TCP Congestion Control (Slow Start, AIMD, Fast Retransmit, Fast Recovery); AWS Load Balancing (ALB vs. NLB), Target Groups, Health Checks, and Auto Scaling.*

| Category | File | Description |
| :--- | :--- | :--- |
| **Notes (Slides)** | [009. The Transport Layer - Multiplexing, Ports, UDP and the TCP Connection.pdf](01_Notes/009.%20The%20Transport%20Layer%20-%20Multiplexing,%20Ports,%20UDP%20and%20the%20TCP%20Connection.pdf) | Ports, 4-tuple sockets, UDP checksum/header, TCP segment structure & 3-way handshake (28 pages) |
| **Notes (Slides)** | [010. Reliable Data Transfer and TCP Flow Control.pdf](01_Notes/010.%20Reliable%20Data%20Transfer%20and%20TCP%20Flow%20Control.pdf) | Stop-and-Wait, pipelining, Go-Back-N, Selective Repeat, sequence/ACK numbers & `rwnd` flow control (27 pages) |
| **Notes (Slides)** | [011-012. TCP Congestion Control Algorithms.pdf](01_Notes/011-012.%20TCP%20Congestion%20Control%20Algorithms.pdf) | Sliding window, Slow Start, AIMD, Fast Retransmit, Fast Recovery, `cwnd` trace & TCP CUBIC (23 pages) |

---

### Unit 4: Network Layer — Addressing & VPC Routing (Weeks 7–8)
*IPv4 packet format, classful addressing vs. CIDR, and RFC 1918 private blocks; VLSM subnetting and AWS VPC subnet design (including AWS's 5 reserved IPs per subnet); NAT, PAT, DHCP (DORA), VPC Route Tables, Internet Gateway (IGW), and NAT Gateway; ICMP diagnostics (`ping`, `traceroute`) and IPv6.*

| Category | File | Description |
| :--- | :--- | :--- |
| **Notes (Slides)** | [013. Addressing the World - IPv4, Classful History and CIDR.pdf](01_Notes/013.%20Addressing%20the%20World%20-%20IPv4,%20Classful%20History%20and%20CIDR.pdf) | IPv4 structure, Class A/B/C history, CIDR prefix masks, private IP ranges & Longest Prefix Match (26 pages) |
| **Notes (Slides)** | [014. Subnetting in Practice and Designing an AWS VPC.pdf](01_Notes/014.%20Subnetting%20in%20Practice%20and%20Designing%20an%20AWS%20VPC.pdf) | Binary subnetting, VLSM, Public vs. Private AWS subnets, and the 5-reserved-IPs rule (23 pages) |
| **Notes (Slides)** | [015. NAT, PAT, DHCP and VPC Routing.pdf](01_Notes/015.%20NAT,%20PAT,%20DHCP%20and%20VPC%20Routing.pdf) | NAT, Port Address Translation (PAT), DHCP DORA, VPC Route Tables, IGW & NAT Gateway (33 pages) |
| **Notes (Slides)** | [016. Diagnostics with ICMP and the Move to IPv6.pdf](01_Notes/016.%20Diagnostics%20with%20ICMP%20and%20the%20Move%20to%20IPv6.pdf) | ICMP message types (`ping`, `traceroute` TTL expiry), IPv4 exhaustion, and IPv6 header/addressing (21 pages) |

---

### Unit 5: Routing & Network Security (Weeks 9–10)
*Link-State routing (Dijkstra) and Distance-Vector routing (Bellman-Ford, count-to-infinity, split horizon / poisoned reverse); intra-AS vs. inter-AS protocols (RIP, OSPF, BGP) and AWS route tables; stateful vs. stateless firewalls, AWS Security Groups vs. NACLs; MITM, DNS spoofing, DDoS, VPNs, AWS WAF, AWS Shield, ACM, and VPC Flow Logs.*

| Category | File | Description |
| :--- | :--- | :--- |
| **Notes (Slides)** | [019. Link-State and Distance-Vector Routing - Dijkstra and Bellman-Ford.pdf](01_Notes/019.%20Link-State%20and%20Distance-Vector%20Routing%20-%20Dijkstra%20and%20Bellman-Ford.pdf) | Lecture 17: Shortest-path routing, Dijkstra trace, Bellman-Ford updates, split horizon & poisoned reverse (17 pages) |
| **Notes (Slides)** | [020. Routing Protocols in the Wild - RIP, OSPF, BGP and AWS Route Tables.pdf](01_Notes/020.%20Routing%20Protocols%20in%20the%20Wild%20-%20RIP,%20OSPF,%20BGP%20and%20AWS%20Route%20Tables.pdf) | Lecture 18: Autonomous Systems, RIP vs. OSPF vs. BGP (AS-PATH/policy) & AWS route tables (21 pages) |
| **Notes (Slides)** | [021. Network Security I - Firewalls, Security Groups and NACLs.pdf](01_Notes/021.%20Network%20Security%20I%20-%20Firewalls,%20Security%20Groups%20and%20NACLs.pdf) | Lecture 19: 5-tuple filtering, stateful vs. stateless firewalls, AWS Security Groups vs. NACLs (23 pages) |
| **Notes (Slides)** | [022. Network Security II - Attacks, VPNs and Cloud Defences.pdf](01_Notes/022.%20Network%20Security%20II%20-%20Attacks,%20VPNs%20and%20Cloud%20Defences.pdf) | Lecture 20: MITM, DNS spoofing, DDoS, IPsec/TLS VPNs, AWS WAF, Shield, ACM & VPC Flow Logs (23 pages) |

---

### Unit 6: Data Link Layer, Physical Layer & Cloud at Scale (Weeks 11–12)
*48-bit MAC addresses, ARP resolution, Ethernet switching and CSMA/CD; IEEE 802.11 WiFi, CSMA/CA, hidden terminals (RTS/CTS), WPA2/WPA3, parity, checksum, and CRC binary XOR division; physical transmission media, NRZ/Manchester encoding, and Shannon–Hartley capacity ($C = B\log_2(1+\text{SNR})$); AWS VPC Peering, Transit Gateway, VPC Endpoints, Site-to-Site VPN, Direct Connect, and CloudFront.*

| Category | File | Description |
| :--- | :--- | :--- |
| **Notes (Slides)** | [023-024. The Data Link Layer - MAC Addresses, ARP and Ethernet.pdf](01_Notes/023-024.%20The%20Data%20Link%20Layer%20-%20MAC%20Addresses,%20ARP%20and%20Ethernet.pdf) | Lecture 21: Link-layer framing, MAC addresses, ARP tables, switch learning/flooding & CSMA/CD (29 pages) |
| **Notes (Slides)** | [025. WiFi, CSMA-CA and Detecting Bit Errors.pdf](01_Notes/025.%20WiFi,%20CSMA-CA%20and%20Detecting%20Bit%20Errors.pdf) | Lecture 22: WiFi 802.11, CSMA/CA, hidden terminal, WPA2/WPA3, parity, checksum & worked CRC example (21 pages) |
| **Notes (Slides)** | [026. The Physical Layer - Transmission Media, Encoding and the Shannon Limit.pdf](01_Notes/026.%20The%20Physical%20Layer%20-%20Transmission%20Media,%20Encoding%20and%20the%20Shannon%20Limit.pdf) | Lecture 23: Twisted pair, coax, fibre, wireless, NRZ/Manchester encoding & Shannon–Hartley capacity (20 pages) |
| **Notes (Slides)** | [027. Cloud at Scale - Peering, Transit Gateway, Endpoints, Direct Connect and CloudFront.pdf](01_Notes/027.%20Cloud%20at%20Scale%20-%20Peering,%20Transit%20Gateway,%20Endpoints,%20Direct%20Connect%20and%20CloudFront.pdf) | Lecture 24: Multi-VPC scale, Peering $n(n-1)/2$, Transit Gateway, Gateway/Interface Endpoints, Direct Connect & CloudFront (23 pages) |

---

## End-Semester Examination Prep (`05_Exam_Prep/`)

*Pen-and-paper exam (`CSA01C3203` / `CSAI321`) · **3 Hours · 100 Marks** (**Section A:** 15×2 = 30 MCQs; **Section B:** 5×2 = 10 Comprehension; **Section C:** 5 of 6 × 12 = 60 Subjective with compulsory labelled diagrams). **Scientific calculators are prohibited.***

| Resource | File | Description |
| :--- | :--- | :--- |
| **Master End-Sem Study Guide** | [00_CN_EndSem_Master_Study_Guide.md](docs/00_CN_EndSem_Master_Study_Guide.md) | Complete Units 1–6 study guide, revision order, formulas, port/layer reference & AWS cheat sheet |
| **Official Syllabus (PDF)** | [CN_EndSem_Syllabus.pdf](05_Exam_Prep/CN_EndSem_Syllabus.pdf) | Official End-Semester Exam Syllabus covering all 24 lectures (Units 1–6) & 5 numerical topics |
| **Exam Pattern Summary** | [endsem.txt](05_Exam_Prep/endsem.txt) | Official paper split (30/10/60), rules, syllabus outline, and numerical checklist |
| **Sample Practice Paper** | [CN_Sample_Practice_Paper.docx](05_Exam_Prep/CN_Sample_Practice_Paper.docx) | Official 100-mark End-Term Practice Paper (Sections A, B, and C) |
| **Sample Paper Solutions (Full)** | [CN_Sample_Paper_Complete_Solutions.md](05_Exam_Prep/CN_Sample_Paper_Complete_Solutions.md) | Complete solutions for **all** questions in the sample paper, including Q4, Q5 & Q6 |
| **Sample Paper Solutions (PDF)** | [CN_Sample_Paper_Solutions_Q1_to_Q3.pdf](05_Exam_Prep/CN_Sample_Paper_Solutions_Q1_to_Q3.pdf) | Illustrated instructor PDF solutions covering Sections A, B, and Section C Q1–Q3 |
| **Objective Practice Bank** | [CN_Practice_Objective_Bank.md](05_Exam_Prep/CN_Practice_Objective_Bank.md) | 25 MCQs, 2 Column-Matching sets, 10 Fill-in-the-blanks, 10 True/False + Answer Key |
| **Subjective & Numerical Bank** | [CN_Practice_Subjective_and_Numerical_Bank.md](05_Exam_Prep/CN_Practice_Subjective_and_Numerical_Bank.md) | 12 diagram-compulsory subjective prompts + 15 calculator-free numericals across all 5 categories |

### Past Assessments Archive (`05_Exam_Prep/Past_Assessments/`)
| Assessment | File | Description |
| :--- | :--- | :--- |
| **All Subjective Questions** | [All_Subjective_Questions.pdf](05_Exam_Prep/Past_Assessments/All_Subjective_Questions.pdf) | Consolidated archive of all 9 past subjective questions (Mid-Sem Q1–Q5, Re-Contest Q6–Q7, Contest 1 Q8–Q9) |
| **Mid-Sem 2026 Solutions** | [Mid_Sem_2026_Quiz_Solutions.pdf](05_Exam_Prep/Past_Assessments/Mid_Sem_2026_Quiz_Solutions.pdf) | 25-question Mid-Semester quiz archive with worked explanations & diagrams (Oct 13, 2026) |
| **Contest 1 (MCQ)** | [Contest_01_MCQ.pdf](05_Exam_Prep/Past_Assessments/Contest_01_MCQ.pdf) | Contest 1 10-question MCQ assessment with explanations (Sep 4, 2026) |
| **Contest 1 (Bonus)** | [Contest_01_Bonus.pdf](05_Exam_Prep/Past_Assessments/Contest_01_Bonus.pdf) | Contest 1 Bonus question & transport/multiplexing answer key |
| **Re-Contest (Comprehension)** | [Contest_01_Re_Comprehension.pdf](05_Exam_Prep/Past_Assessments/Contest_01_Re_Comprehension.pdf) | Re-Contest 5-question comprehension paper & key concepts (Sep 15, 2026) |
| **Re-Contest (Bonus)** | [Contest_01_Re_Bonus.pdf](05_Exam_Prep/Past_Assessments/Contest_01_Re_Bonus.pdf) | Re-Contest Bonus matching question & visual concept mapping |

---

## How to Use These Materials

1. **Start with the Master Study Guide:** Read [00_CN_EndSem_Master_Study_Guide.md](docs/00_CN_EndSem_Master_Study_Guide.md) for the suggested revision sequence, formula sheets, and quick reference tables.
2. **Review Lecture Slides by Unit:** Open the corresponding slides in `01_Notes/` for deeper visual diagrams and worked examples (especially `014`, `015`, `019`, `021`, `025`, `026`, and `027`).
3. **Practice Calculator-Free Numericals & Diagrams:** Work through all 15 numericals in [CN_Practice_Subjective_and_Numerical_Bank.md](05_Exam_Prep/CN_Practice_Subjective_and_Numerical_Bank.md) and the 9 past subjective problems in [All_Subjective_Questions.pdf](05_Exam_Prep/Past_Assessments/All_Subjective_Questions.pdf) by hand with labelled topologies/sequence diagrams.
4. **Take a Timed Mock:** Complete [CN_Sample_Practice_Paper.docx](05_Exam_Prep/CN_Sample_Practice_Paper.docx) in 3 hours without a scientific calculator, then verify every step in [CN_Sample_Paper_Complete_Solutions.md](05_Exam_Prep/CN_Sample_Paper_Complete_Solutions.md).
