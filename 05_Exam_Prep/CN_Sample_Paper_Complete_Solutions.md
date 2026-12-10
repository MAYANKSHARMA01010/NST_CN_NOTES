# Computer Networks Sample Practice Paper — Complete Solutions

**Course:** Computer Networks (`CSA01C3203` / `CSAI321`, Semester 5)  
**Source Paper:** [CN_Sample_Practice_Paper.docx](CN_Sample_Practice_Paper.docx)  
**Partial Instructor PDF:** [CN_Sample_Paper_Solutions_Q1_to_Q3.pdf](CN_Sample_Paper_Solutions_Q1_to_Q3.pdf) *(covers Sections A, B, and Section C Q1–Q3; this document completes **all** sections including **Q4, Q5, and Q6**).*

---

## Section A: Multiple Choice (15 × 2 = 30 Marks)

| Q# | Answer | Key Concept & Rationale |
| :---: | :---: | :--- |
| **1** | **B** | Output queue (buffer) is full, so the router has no space for the arriving packet and discards it (**tail drop / packet loss**). |
| **2** | **D** | Every workstation connects via its own dedicated cable to a central switch → **Star** topology. |
| **3** | **D** | An Ethernet hub is a Layer-1 repeater with no MAC table; it repeats incoming signals out of **all other connected ports**. |
| **4** | **C** | **DHCP** (DORA: Discover, Offer, Request, Ack) automatically assigns IPv4 address, subnet mask, default gateway, and DNS server. |
| **5** | **B** | Default route (`0.0.0.0/0`) has prefix length `0`, so by longest-prefix match it is chosen only **when no more specific route matches**. |
| **6** | **D** | A TCP connection is uniquely identified by the 4-tuple `(src IP, src port, dst IP, dst port)`. Here server IP, server port, and client port match, so **Client IP address** distinguishes them. |
| **7** | **A** | **Wireshark** captures packets on the client NIC and decodes plain HTTP methods and headers (`ping`/`traceroute` use ICMP; `dig` queries DNS). |
| **8** | **C** | **DNS** maps domain names to IP addresses; updating the `A` record lets users keep typing the same domain name. |
| **9** | **D** | HTTP/2 uses **stream multiplexing** (interleaving frames with stream IDs) over a single TCP connection. |
| **10** | **B** | TLS provides confidentiality (encryption), integrity (MAC/AEAD), and authentication (certificates) **to protect data in transit**. |
| **11** | **A** | **CDN edge servers** cache static images geographically closer to global viewers, reducing RTT and origin load. |
| **12** | **C** | **Amazon EC2** provides virtual machines on which a team can install and run its own web server. |
| **13** | **B** | Unhealthy targets fail health checks and are pulled out of rotation; the load balancer routes new requests to the **two healthy backends**. |
| **14** | **D** | $\text{RTT} = 8\text{ ms (forward)} + 8\text{ ms (reverse)} = \mathbf{16\text{ ms}}$. |
| **15** | **A** | Decrementing $\text{TTL}=1$ gives $\text{TTL}=0$; the router **drops the packet** and sends back an ICMP Time Exceeded (Type 11) message. |

---

## Section B: Comprehension (5 × 2 = 10 Marks)

**Given:** Workstation `10.14.8.22/24`, default gateway `10.14.8.1`, lab server `10.14.8.60/24`, remote server `10.14.9.20`, no NAT, empty ARP cache.

1. **same** — With `/24` (`255.255.255.0`), both `10.14.8.22` and `10.14.8.60` belong to network `10.14.8.0/24`.
2. **MAC** (hardware / Ethernet) — Direct Layer-2 delivery on the same subnet requires the lab server's MAC address (resolved via ARP).
3. **10.14.8.1** — `10.14.9.20` is in `10.14.9.0/24` (off-subnet), so the workstation forwards the packet to its default gateway `10.14.8.1`.
4. **ARP** (Address Resolution Protocol) — Broadcast ARP Request (`Who has 10.14.8.1?`) yields the gateway's MAC address in an ARP Reply.
5. **10.14.9.20** — End-to-end Layer-3 destination IP remains `10.14.9.20`; only the hop-by-hop Layer-2 destination MAC is set to the gateway's MAC.

---

## Section C: Subjective (Attempt 5 of 6 × 12 = 60 Marks)

> *Note: Q1–Q3 are also illustrated in [CN_Sample_Paper_Solutions_Q1_to_Q3.pdf](CN_Sample_Paper_Solutions_Q1_to_Q3.pdf). Full solutions for **all 6 questions (Q1–Q6)** are included below.*

### Q1. Ethernet Forwarding on a LAN

**Assumptions:** Switch ports `P1` → Printer (`AA-01`), `P2` → Desktop (`BB-02`), `P3` → Laptop (`CC-03`). Switch MAC table initially empty; Desktop already knows Printer's MAC `AA-01` (no ARP needed).

#### (a) Topology & Frame Trace (5 Marks)
```text
+-----------------+     P1     +----------------+     P2     +-----------------+
| Printer (AA-01) |------------| Ethernet Switch|------------| Desktop (BB-02) |
+-----------------+            +----------------+            +-----------------+
                                       | P3
                               +----------------+
                               | Laptop (CC-03) |
                               +----------------+
```
1. **Frame 1 (Desktop → Printer):** `Src MAC = BB-02`, `Dst MAC = AA-01`, enters switch on `P2`. Switch learns `(BB-02 -> P2)`. Because `AA-01` is not in the MAC table (**unknown unicast**), the switch **floods** Frame 1 out `P1` and `P3` (never back out `P2`). Printer accepts it; Laptop discards it.
2. **Reply (Printer → Desktop):** `Src MAC = AA-01`, `Dst MAC = BB-02`, enters switch on `P1`. Switch learns `(AA-01 -> P1)`. Because `BB-02` is already in the table on `P2`, the switch **unicast-forwards** the reply only out `P2`. Laptop does not receive it.

#### (b) MAC Address Table Evolution (4 Marks)
- **Initially:** *(empty)*
- **After Frame 1 (`P2`):** `BB-02 | P2`
- **After Reply (`P1`):** `BB-02 | P2`, `AA-01 | P1`

#### (c) Subsequent Frame (Desktop → Printer) (3 Marks)
- `Dst MAC = AA-01` is now present in the MAC table mapped to `P1`.
- The switch refreshes the aging timer for `(BB-02 -> P2)` and **directly forwards** the frame solely out **`P1`**, eliminating flooding to `P3` (Laptop).

---

### Q2. IPv4 Subnet Troubleshooting

**Given:** LAN `172.20.4.0/24`; Host A = `172.20.4.18/24` (correct); Host B = `172.20.4.34/28` (misconfigured); connected to same switch.

#### (a) Topology & Calculated Network Addresses (5 Marks)
```text
+-----------------------+          +-----------------+          +-----------------------+
| Host A                |          | Ethernet Switch |          | Host B                |
| 172.20.4.18/24        |----------| (Same Broadcast |----------| 172.20.4.34/28        |
| Mask: 255.255.255.0   |          |     Domain)     |          | Mask: 255.255.255.240 |
+-----------------------+          +-----------------+          +-----------------------+
```
- **Host A (`/24`, mask `255.255.255.0`):** `172.20.4.18 AND 255.255.255.0` = **`172.20.4.0/24`** (range `.0`–`.255`).
- **Host B (`/28`, mask `255.255.255.240`, block size = $256 - 240 = 16$):** Multiples of 16 in 4th octet: `0, 16, 32, 48, ...`. Since `34` lies in `32..47`, Host B calculates network **`172.20.4.32/28`** (usable `.33`–`.46`, broadcast `.47`).

#### (b) Mutual Subnet Perspective (4 Marks)
- **Host A's perspective:** Applies its own `/24` mask to Host B's IP `172.20.4.34` → `172.20.4.0`, which matches Host A's network `172.20.4.0`. Host A believes Host B is **on the same subnet** and sends ARP directly for `172.20.4.34`.
- **Host B's perspective:** Applies its own `/28` mask to Host A's IP `172.20.4.18` → `172.20.4.16` (in `16..31`), which does **not** match Host B's network `172.20.4.32`. Host B believes Host A is **on a different subnet**, so Host B tries to send replies to its default gateway instead of ARPing directly for Host A, breaking local communication.

#### (c) Corrected Prefix & Effect (3 Marks)
- Change Host B's prefix from `/28` to **`/24`** (subnet mask **`255.255.255.0`**).
- Both hosts now compute `172.20.4.0/24` for both `.18` and `.34`, treat each other as local, resolve each other's MAC addresses via ARP across the switch, and exchange frames directly.

---

### Q3. TCP Flow Control During a File Upload

**Given:** `rwnd = 6,000 bytes`, `BytesInFlight = 4,000 bytes`, `cwnd > rwnd`. Later `rwnd = 0`.

#### (a) Additional Bytes Allowed (3 Marks)
$$\text{Effective Window} = \min(\text{cwnd}, \text{rwnd}) = \text{rwnd} = 6{,}000\text{ bytes}$$
$$\text{Additional Bytes Allowed} = \text{rwnd} - \text{BytesInFlight} = 6{,}000 - 4{,}000 = \mathbf{2{,}000\text{ bytes}}$$

#### (b) Zero-Window & Recovery Sequence Diagram (5 Marks)
```text
Sender (Client)                                     Receiver (Server)
     |                                                     |
     |--- Data (2,000 B) --------------------------------->|  (Buffer now full)
     |<-- ACK, rwnd = 0 (Zero-Window Advertisement) -------|  Sender stops sending data;
     |                                                     |  starts Persist Timer
     |--- Zero-Window Probe (ZWP, 1 byte) ---------------->|  (If timer expires)
     |<-- ACK, rwnd = 0 -----------------------------------|
     |                                                     |  [App reads from recv buffer]
     |<-- Window Update (ACK, rwnd = 4,000) ---------------|  Space freed in buffer
     |--- Normal Data Segments Resume -------------------->|
```
- **When normal transmission resumes:** Once the receiving application reads data from the receive buffer, the receiver sends a **Window Update** (`ACK` with `rwnd > 0`), or replies with `rwnd > 0` to a sender **Zero-Window Probe (ZWP)** triggered by the **persist timer** (which prevents deadlock if the pure-ACK window update is lost).

#### (c) Flow Control vs. Congestion Control (4 Marks)
- **Flow Control (`rwnd`):** Receiver-driven end-to-end protection. Prevents a fast sender from overflowing a slow **receiver's socket buffer**; advertised explicitly in every TCP header's `Window Size` field.
- **Congestion Control (`cwnd`):** Sender-driven network protection. Prevents senders from overwhelming intermediate **router queues and shared links**; inferred implicitly via packet loss (3 duplicate ACKs / timeouts) or ECN, and governed by Slow Start, AIMD, and Fast Recovery.
- Overall sender limit: $\text{BytesInFlight} \le \min(\text{cwnd}, \text{rwnd})$.

---

### Q4. HTTP Cache Revalidation *(Completed Solution)*

**Given:** Browser holds a stale cached copy of a course timetable previously served with `ETag: "v7"`.

#### (a) Conditional Request Diagram (4 Marks)
```text
Browser (Cache has ETag: "v7")                  Origin / Cache Server
     |                                                   |
     |--- GET /timetable HTTP/1.1 ---------------------->|
     |    Host: college.example.edu                      |
     |    If-None-Match: "v7"                            |
     |                                                   |  [Compare "v7" vs current ETag]
```
- **Conditional header:** `If-None-Match: "v7"` (sent in the `GET` request so the server validates whether the cached representation still matches the current resource version).

#### (b) Unchanged Resource Response (4 Marks)
```text
Browser                                         Origin / Cache Server
     |<-- HTTP/1.1 304 Not Modified ---------------------|
     |    ETag: "v7"                                     |
     |    Cache-Control: max-age=3600                    |
```
- **Response status:** **`304 Not Modified`**.
- **Does it include the timetable body?** **No** — a `304` response has **no message body**, saving bandwidth and transfer time.
- **What the browser displays:** The browser refreshes the cache freshness metadata (e.g., `Cache-Control` / `Expires` TTL) and renders the **existing cached timetable** from local cache.

#### (c) Updated Resource (`ETag: "v8"`) Response (4 Marks)
```text
Browser                                         Origin / Cache Server
     |--- GET /timetable HTTP/1.1 ---------------------->|
     |    If-None-Match: "v7"                            |
     |<-- HTTP/1.1 200 OK -------------------------------|
     |    ETag: "v8"                                     |
     |    Cache-Control: max-age=3600                    |
     |    [Full updated timetable body]                  |
```
- **Server response:** **`200 OK`** with header `ETag: "v8"` and the **full new timetable body**.
- **Browser action:** Discards the stale `"v7"` entry, stores the new representation alongside `ETag: "v8"` (and updated cache headers), and displays the newly downloaded timetable to the user.

---

### Q5. Latency Along a Multi-Link Path *(Completed Solution)*

**Given:** Path `Sensor -> Link 1 -> Router 1 -> Link 2 -> Router 2 -> Link 3 -> Collector`.
- Propagation delays: $d_{\text{prop},1} = 4\text{ ms}$, $d_{\text{prop},2} = 7\text{ ms}$, $d_{\text{prop},3} = 3\text{ ms}$.
- Processing delays: $d_{\text{proc},R1} = 1\text{ ms}$, $d_{\text{proc},R2} = 1\text{ ms}$.
- Queuing delay at busy times (Router 1 only): $d_{\text{queue},R1} = 12\text{ ms}$ ($0\text{ ms}$ at quiet times).
- Transmission and other delays ignored ($d_{\text{trans}} = 0$).

#### (a) Labelled Path Diagram (4 Marks)
```text
+--------+  4 ms   +----------+  7 ms   +----------+  3 ms   +-----------+
| Sensor |-------->| Router 1 |-------->| Router 2 |-------->| Collector |
+--------+  Link 1 +----------+  Link 2 +----------+  Link 3 +-----------+
                   | proc: 1ms          | proc: 1ms
                   | queue:             | queue: 0ms
                   |  0ms (quiet)
                   | 12ms (busy)
```

#### (b) One-Way Delay Calculations (4 Marks)
$$\text{One-Way Delay} = \sum d_{\text{prop}} + \sum d_{\text{proc}} + \sum d_{\text{queue}}$$
- **Quiet times ($d_{\text{queue}} = 0$):**
  $$D_{\text{quiet}} = (4 + 7 + 3) + (1 + 1) + 0 = 14 + 2 = \mathbf{16\text{ ms}}$$
- **Busy times ($d_{\text{queue}, R1} = 12\text{ ms}$):**
  $$D_{\text{busy}} = (4 + 7 + 3) + (1 + 1) + 12 = 14 + 2 + 12 = \mathbf{28\text{ ms}}$$

#### (c) Which Change Lowers Busy-Time Delay More? (4 Marks)
- **Option 1 — Halve Link 2's propagation delay** ($7\text{ ms} \to 3.5\text{ ms}$):
  $$D_{\text{opt1}} = (4 + 3.5 + 3) + (1 + 1) + 12 = 10.5 + 2 + 12 = \mathbf{24.5\text{ ms}} \quad (\text{saves } 3.5\text{ ms})$$
- **Option 2 — Remove Router 1's busy-time queue** ($12\text{ ms} \to 0\text{ ms}$):
  $$D_{\text{opt2}} = (4 + 7 + 3) + (1 + 1) + 0 = \mathbf{16\text{ ms}} \quad (\text{saves } 12\text{ ms})$$
- **Conclusion:** **Removing the busy-time queue** lowers busy-time delay far more ($16\text{ ms}$ vs. $24.5\text{ ms}$, saving $12\text{ ms}$ vs. $3.5\text{ ms}$).

---

### Q6. Comparing HTTP and HTTPS Captures *(Completed Solution)*

**Given:** Two browsers fetch the same page from the same server — one via **HTTP/TCP**, one via **HTTPS (HTTP over TLS/TCP)**; Wireshark runs on the client without TLS decryption keys.

#### (a) Labelled Exchange Diagrams (5 Marks)
```text
Case 1: Plain HTTP over TCP                  Case 2: HTTPS (HTTP over TLS over TCP)
Client                 Server                Client                 Server
  |--- TCP SYN --------->|                     |--- TCP SYN --------->|
  |<-- TCP SYN-ACK ------|                     |<-- TCP SYN-ACK ------|
  |--- TCP ACK --------->|                     |--- TCP ACK --------->|
  |                      |                     |=== TLS Handshake ====|
  |--- HTTP GET / ------>| (Plaintext)         |--- ClientHello ----->| (SNI visible)
  |<-- HTTP 200 OK ------| (Plaintext)         |<-- ServerHello,Cert--| (Cert visible)
  |                      |                     |--- Key Exchange ---->|
  |                      |                     |<== Encrypted TLS ===>|
  |                      |                     |--- [Encrypted HTTP]->| (Opaque)
  |                      |                     |<-- [Encrypted Resp]--| (Opaque)
```

#### (b) Visibility of HTTP Method, Path, and Response Headers (4 Marks)
- **HTTP capture:** **Yes — all three are readable.** HTTP transmits its request line (method + path), headers, and body in plaintext directly inside TCP segments, so Wireshark's HTTP dissector displays them in full.
- **HTTPS capture (without keys):** **No — none of them are readable.** Once the TLS handshake finishes, the entire HTTP message (method, URL path, headers, cookies, and body) is encrypted inside TLS Application Data records. Without session/private keys, Wireshark sees only opaque encrypted bytes.

#### (c) Endpoint Detail Still Visible in HTTPS & Header/Field (3 Marks)
*(Any one of the following clearly identified details earns full credit; SNI is the canonical application/TLS detail:)*
1. **Target hostname (domain name)** — visible in plaintext inside the **TLS `ClientHello` SNI (Server Name Indication) extension** (so the server/CDN knows which certificate to present). *(Also: server identity/CN/SAN is visible in the plaintext `Certificate` message in TLS 1.2; server IP address & port `443` remain visible in the **IPv4/IPv6 and TCP headers** because lower layers are not encrypted by TLS.)*
