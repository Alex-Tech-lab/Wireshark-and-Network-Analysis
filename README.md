# Wireshark and Network Analysis

![Tool](https://img.shields.io/badge/Tool-Wireshark-1679A7?style=flat-square&logo=wireshark)
![Cost](https://img.shields.io/badge/Estimated%20Cost-%240-brightgreen?style=flat-square)
![Duration](https://img.shields.io/badge/Duration-2--4%20hours-orange?style=flat-square)
![Cert Alignment](https://img.shields.io/badge/Certs-Network%2B%20%7C%20Security%2B%20%7C%20CySA%2B-purple?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=flat-square)

---

Lab Video Link - https://www.loom.com/share/5156e05f822c4567a25e2b44f90a42d0

---

## Overview

Networks carry everything — emails, database queries, login credentials, file transfers, API calls. When something goes wrong, the network is almost always involved. Wireshark is the industry-standard tool for looking at exactly what is happening at the packet level: who is talking to whom, what protocol they are using, whether a connection succeeded or failed, and in some cases, exactly what data crossed the wire.

This lab builds the packet analysis skills used daily by SOC analysts, network engineers, and incident responders. Every exercise is hands-on — you generate real traffic, capture it, filter it, and read what the packets are telling you.

---

## Architecture — How Wireshark Captures Traffic

```
  Internet
  (remote servers)
       │
       ▼
  ┌─────────┐      ┌──────────────────────────────────────────────────┐
  │ Router  │─────▶│                  Your machine                    │
  │ Gateway │      │                                                  │
  └─────────┘      │  ┌──────────────────────────────────────────┐   │
       │           │  │  NIC — promiscuous mode                  │   │
  ┌─────────┐      │  │  Captures all frames, not just own MAC   │   │
  │ Switch  │      │  └──────────────────┬───────────────────────┘   │
  │ Layer 2 │      │                     │                            │
  └─────────┘      │  ┌──────────────────▼───────────────────────┐   │
                   │  │  libpcap / Npcap                         │   │
                   │  │  Kernel capture layer · raw frames       │   │
                   │  └──────────────────┬───────────────────────┘   │
                   │                     │                            │
                   │  OS network stack   │                            │
                   │  Layer 4 — TCP/UDP  │                            │
                   │  Layer 3 — IP       │                            │
                   │  Layer 2 — Ethernet │                            │
                   │                     ▼                            │
                   │  ┌──────────────────────────────────────────┐   │
                   │  │  Wireshark packet list                   │   │
                   │  └──────────────────────────────────────────┘   │
                   │                     │                            │
                   │  ┌──────────────────▼───────────────────────┐   │
                   │  │  Display filters                         │   │
                   │  │  dns · http · tcp · ip.addr == x.x.x.x  │   │
                   │  └──────────────────────────────────────────┘   │
                   └──────────────────────────────────────────────────┘
```

> **Promiscuous mode:** Normally a NIC only captures packets addressed to your machine. In promiscuous mode, it captures every frame on the network segment — which is what Wireshark enables automatically when you start a capture. On a modern switched network you will primarily see your own traffic plus broadcast traffic. On a network with port mirroring configured, you can see all traffic on the segment.

---

## Lab Details

| Field | Value |
|---|---|
| Tool | Wireshark — free and open source, no account, no expiration |
| Platform | Windows, macOS, Linux |
| Estimated cost | $0 |
| Time to complete | 2–4 hours across sessions |
| Cert alignment | CompTIA Network+ · Security+ · CySA+ |

---

## Who This Lab Is For

| Role | How this lab applies |
|---|---|
| Network Engineer | Diagnose connectivity issues by seeing exactly where packets are dropped or delayed |
| SOC Analyst | Identify malicious traffic patterns, extract indicators of compromise from packet captures |
| Cloud Security Engineer | The mental model from Wireshark transfers directly to Azure Network Watcher and VPC flow logs |
| Help Desk | Prove a reported network issue is real and determine whether it is client-side or server-side |

---

## Key Concepts — Read Before Starting

These concepts appear throughout every exercise. Understanding them upfront makes every step faster and the skills transferable.

### What is a packet?
A packet is a small unit of data travelling across a network. When you send an email or load a web page, that data does not travel as one piece — it gets broken into hundreds or thousands of smaller packets. Each packet has a **header** containing the source IP, destination IP, and port number, and a **payload** containing the actual data. Packets travel independently and get reassembled at the destination. Wireshark captures and shows you each individual packet.

### What is a network protocol?
A protocol is a set of rules defining how data is formatted and transmitted. Different protocols handle different jobs — DNS translates domain names to IP addresses, HTTP transfers web content, TCP ensures reliable delivery, ICMP handles ping and diagnostics. Each protocol has its own port number and packet structure. Wireshark lets you filter by protocol to see only the traffic relevant to your investigation.

### What is the TCP three-way handshake?

```
  Your machine          Server
       │                  │
       │──── SYN ────────▶│   "I want to connect"
       │                  │
       │◀─── SYN-ACK ─────│   "Request received, connection accepted"
       │                  │
       │──── ACK ────────▶│   "Confirmed, ready to send data"
       │                  │
       │◀══ Data exchange ▶│
```

Before two machines can exchange data over TCP they perform this three-step connection setup. If you see a SYN but no SYN-ACK, the connection was refused or the server is unreachable. If you see a RST (reset) packet, the connection was forcibly closed. Recognising these patterns is one of the most useful things you can do with a packet capture.

### What is DNS?
DNS translates human-readable domain names like `google.com` into IP addresses like `142.250.80.46`. Every website visit, API call, and email triggers a DNS query first. A **DNS query** asks "what is the IP for this domain?" and the **DNS response** contains the answer. If DNS is broken, nothing works. In a security context, unexpected DNS queries to unusual domains are often the first sign of malware communicating with a command and control server.

### What is HTTP vs HTTPS?
HTTP transfers web content in plaintext — anyone who can see the network traffic can read requests, responses, and credentials submitted in forms. HTTPS is HTTP with TLS encryption: the content is encrypted so even if packets are captured, the data inside cannot be read. This lab demonstrates cleartext credentials over HTTP so you can see exactly what attackers see on unencrypted traffic — and exactly why HTTPS became mandatory.

---

## What You Will Learn

| Skill | Real-world application |
|---|---|
| Capture live network traffic | The foundational skill — you cannot analyse what you cannot see |
| Apply display filters | Production captures generate millions of packets; filters find the ten that matter in seconds |
| Read TCP handshakes | Recognise a normal connection versus a failed one without guessing |
| Identify DNS queries and responses | DNS is involved in virtually every network action — seeing it in packets builds intuition that transfers to cloud DNS troubleshooting |
| Spot cleartext credentials in HTTP | Hands-on demonstration of why HTTPS matters — you will see actual credentials in plaintext |
| Follow TCP streams | Reassemble the full conversation between two hosts from individual packets — essential for incident investigation |

---

## Step 1 — Install Wireshark

Wireshark is completely free and open source. No account, no trial, no licence.

Download from [wireshark.org/download.html](https://wireshark.org/download.html)

| OS | Download | Notes |
|---|---|---|
| Windows | Windows x64 Installer (.exe) | Accept all defaults. Install **Npcap** when prompted — required for packet capture |
| macOS | macOS Arm or Intel (.dmg) | Allow ChmodBPF when prompted — this grants Wireshark permission to access network interfaces |
| Linux | Package manager | `sudo apt install wireshark` on Ubuntu/Debian. Add yourself to the `wireshark` group |

```bash
# Linux only — add yourself to the wireshark group (log out and back in after running this)
sudo usermod -aG wireshark $USER

# Verify the install
wireshark --version
```

---

## Step 2 — Your First Capture

This step gets you comfortable with the interface before doing anything complex.

1. Open Wireshark — the welcome screen shows a list of network interfaces with live traffic wave graphs
2. Double-click your active interface (Ethernet or Wi-Fi — pick the one with the most activity in the wave graph)
3. Wireshark starts capturing immediately — packets appear in the list in real time
4. Open a browser and navigate to any website
5. After 30 seconds, click the **red square Stop** button in the toolbar

You now have a capture file in memory containing every frame that passed through the interface during that window. The volume is often overwhelming — hundreds or thousands of packets from 30 seconds of browsing. This is exactly why display filters exist.

> **Display filters vs capture filters:** Capture filters are applied before capturing — they limit what gets recorded. Display filters are applied after capturing — they limit what you see without discarding anything. Always use display filters in this lab. They let you inspect the same capture through different lenses without re-capturing.

---

## Step 3 — Essential Display Filters

Type filters into the filter bar at the top of the Wireshark window and press Enter. The packet list updates instantly.

| Filter | What it shows | When to use it |
|---|---|---|
| `dns` | All DNS queries and responses | Troubleshooting name resolution, spotting unusual domain lookups |
| `http` | Unencrypted HTTP traffic only | Finding cleartext data, debugging web apps without HTTPS |
| `tcp` | All TCP traffic | Starting point for any connectivity investigation |
| `tcp.flags.syn == 1` | TCP SYN packets — connection attempts | Seeing which hosts are trying to connect to what |
| `tcp.flags.reset == 1` | TCP RST packets — connection resets | Finding refused or forcibly closed connections |
| `icmp` | All ICMP traffic including ping | Verifying basic reachability between hosts |
| `ip.addr == 192.168.1.1` | All traffic to or from a specific IP | Isolating a single host in a busy capture |
| `ip.src == 10.0.0.5` | Outbound traffic from one host only | Isolating what a specific machine is sending |
| `tcp.port == 443` | All HTTPS traffic | Identifying encrypted web traffic by port |
| `http.request` | HTTP GET and POST requests only | Finding web requests — useful for spotting data exfiltration |

---

## Step 4 — Guided Exercises

Work through each exercise in order. Each one builds on the previous.

### Exercise A — Capture a DNS Lookup

**What is nslookup?** A built-in command-line tool that manually triggers a DNS lookup. You give it a domain name and it returns the IP address DNS resolves it to. This lets you generate DNS traffic on demand for Wireshark to capture.

> **Important:** Run `nslookup` in a separate terminal window on your local machine — not inside Wireshark. Wireshark is a capture and analysis tool, not a terminal. The workflow is: start a capture in Wireshark, switch to a terminal, run the command, switch back to Wireshark and stop the capture.

**How to open your terminal:**
- Windows: `Win` key → type `cmd` → Enter
- macOS: `Cmd + Space` → type `Terminal` → Enter
- Linux: `Ctrl + Alt + T`

**Steps:**

1. In Wireshark, start a capture on your active interface (blue shark fin icon or double-click the interface)
2. Open a separate terminal window
3. Run: `nslookup google.com`
4. Note the IP address(es) returned in the terminal — this confirms the lookup worked
5. Switch back to Wireshark → click the red Stop button
6. Apply filter: `dns`
7. Find the **query** packet — look for `Standard query A google.com` in the Info column
8. Find the **response** packet — look for `Standard query response A google.com`
9. Click the response packet → expand `Domain Name System (response)` in the detail pane → find the **Answers** section → confirm the IP matches what your terminal returned

**What you just saw:** Your machine sent a DNS query asking for the A record for `google.com`. The DNS server replied with an IP address. Your browser would then use that IP to make the actual connection. This invisible lookup happens before every website visit, API call, and email. In the real world, unexpected DNS queries to unusual domains are often the first indicator of malware phoning home.

---

### Exercise B — Watch the TCP Three-Way Handshake

```
  Your machine              http://example.com
       │                           │
       │──── SYN ─────────────────▶│   Packet 1 — flags: SYN
       │                           │
       │◀─── SYN-ACK ──────────────│   Packet 2 — flags: SYN, ACK
       │                           │
       │──── ACK ─────────────────▶│   Packet 3 — flags: ACK
       │                           │
       │◀════════ Data ════════════▶│   Connection open
```

1. Start a capture
2. Open a browser and navigate to `http://example.com` — use HTTP not HTTPS (makes the handshake easier to see in the clear)
3. Stop the capture
4. Run `nslookup example.com` in a terminal to get the IP address, then apply the filter: `tcp and ip.addr == [that IP]`
5. Find the three sequential packets: SYN → SYN-ACK → ACK

| Packet | Flags | Meaning |
|---|---|---|
| 1st | SYN | Your machine: I want to connect. Here is my sequence number. |
| 2nd | SYN, ACK | The server: Request received. Here is my sequence number. Connection accepted. |
| 3rd | ACK | Your machine: Confirmed. Connection is open. Ready to send data. |

> If you see a SYN but no SYN-ACK following it, the connection was refused or the server is unreachable. If you see a RST (reset) packet, the connection was forcibly closed. These two patterns are the most common things network engineers look for when diagnosing connectivity failures.

---

### Exercise C — Spot Cleartext Credentials in HTTP

> **Educational exercise only.** Only capture on networks and against systems you own or have explicit permission to analyse. Never use these techniques against systems you do not own.

1. Use a test HTTP login form on your local machine, or navigate to a test site that runs over plain HTTP (not HTTPS)
2. Start a capture
3. Submit a login form with a test username and password
4. Stop the capture
5. Apply filter: `http.request.method == POST`
6. Click the POST packet → find the **HTML Form URL Encoded** layer in the packet detail pane
7. The username and password are visible in plaintext

**Why this matters:** Without TLS encryption, anyone on the network path between you and the server — your ISP, a coffee shop router, anyone performing a man-in-the-middle attack — can read credentials exactly as typed. Wireshark is how security teams prove this vulnerability exists and demonstrate it to development teams who push back on adding HTTPS.

---

### Exercise D — Follow a Full TCP Stream

Packet captures are fragments. Stream reconstruction shows you the complete conversation between two hosts — which is what you need to understand what data was transferred and what the server responded with.

1. Capture any HTTP traffic by navigating to an HTTP website
2. Find any HTTP packet in the capture list
3. Right-click it → **Follow → TCP Stream**
4. Wireshark reassembles all packets from that connection into a readable conversation
   - **Red text** = your browser's request
   - **Blue text** = the server's response

> This is how incident responders reconstruct what happened during a network event. The stream view shows the complete conversation, not just fragments, which is essential for understanding what data was exfiltrated, what commands were sent, and what the server returned.

---

## Step 5 — Save and Export Captures

Always save interesting captures. They are evidence of your skills and are the portfolio entries for this lab.

```bash
# Save current capture
File → Save As → choose .pcapng format

# Export only the packets matching your active display filter
# Apply your filter first, then:
File → Export Specified Packets → Displayed

# Re-open a saved capture
File → Open → select your .pcapng file
```

### Command-line capture with tshark

`tshark` is the command-line version of Wireshark, installed alongside it. Useful for capturing on remote servers where a GUI is not available.

```bash
# Capture 1000 packets on eth0 and write to file
tshark -i eth0 -w capture.pcapng -c 1000

# Capture only DNS traffic on eth0
tshark -i eth0 -f "port 53" -w dns-capture.pcapng

# Read a saved capture and apply a display filter
tshark -r capture.pcapng -Y "http.request.method == POST"

# Options reference:
# -i   network interface to capture on
# -w   output file path
# -c   stop after this many packets
# -f   capture filter (BPF syntax, applied before capture)
# -Y   display filter (applied when reading)
# -r   read from a saved capture file instead of live capture
```
