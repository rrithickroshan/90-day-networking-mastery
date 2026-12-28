# 🌐 Day 3 of 90 — TCP/IP Model

![Day 3](https://img.shields.io/badge/Day-3%2F90-blue) ![Phase 1](https://img.shields.io/badge/Phase-1%3A%20Foundations-green) ![Progress](https://img.shields.io/badge/Progress-3.3%25-orange) ![Status](https://img.shields.io/badge/Status-Done-brightgreen)

> **Date:** 28/12/2026  
> **Phase:** Phase 1: Foundations  
> **Topic:** TCP/IP Model  
> **Progress:** 3/90 days (3.3%)  
> **Streak:** 3 days

---

## 📋 Today's Tasks

| Task | Status |
|---|---|
| 📖 Read | ✅ Done (TRUE) |
| ✏️ Redraw | ✅ Done (TRUE) |
| 🔬 Lab | ✅ Done (TRUE) |
| ❓ Quiz | ✅ Done (TRUE) |
| 📝 Notes | ✅ Done (TRUE) |

---

## 📚 Topic Notes — TCP/IP Model

The TCP/IP model is the practical, protocol-based model used on the Internet. It has **4 layers**. Each layer has a specific job and communicates with the layer above and below it.

| # | TCP/IP Layer | Main Job | Protocols / Examples | Data Unit (PDU) |
|---|---|---|---|---|
| 4 | **Application** | Provides network services directly to user applications | HTTP, HTTPS, DNS, DHCP, FTP, SMTP, SSH, Telnet | Data |
| 3 | **Transport** | End-to-end delivery between applications; reliability and flow control (TCP) or fast, connectionless delivery (UDP) | TCP, UDP | Segment (TCP) / Datagram (UDP) |
| 2 | **Internet** | Logical addressing and routing packets across networks | IP (IPv4, IPv6), ICMP, ARP* | Packet |
| 1 | **Network Access (Link)** | Physical transmission over the local link; framing and MAC addressing | Ethernet, Wi-Fi (802.11), PPP | Frame / Bits |

\* ARP is often placed at the boundary between the Internet and Network Access layers; it maps an IP address to a MAC address.

### 1. Application Layer
- The interface between user applications and the network.
- Protocols: **HTTP/HTTPS** (web), **DNS** (name resolution), **DHCP** (automatic IP configuration), **FTP** (file transfer), **SMTP** (email sending), **SSH** (secure remote access).

### 2. Transport Layer
- **TCP (Transmission Control Protocol):** connection-oriented, reliable, ordered delivery with acknowledgements, retransmission, and flow/congestion control. Used by HTTP, HTTPS, FTP, SSH.
- **UDP (User Datagram Protocol):** connectionless, no guarantee of delivery or order, lower overhead. Used by DNS, DHCP, streaming, and VoIP.
- Uses **port numbers** to identify the correct application/service on a host (e.g., HTTP 80, HTTPS 443, DNS 53, SSH 22).

### 3. Internet Layer
- **IP (Internet Protocol):** logical addressing (IPv4 / IPv6) and routing of packets from source host to destination host across multiple networks.
- **ICMP:** diagnostics and error messages (e.g., `ping`, `traceroute`).
- Routers operate mainly at this layer.

### 4. Network Access (Link) Layer
- Handles delivery on the local network segment and the physical medium (cables, radio).
- **Ethernet** and **Wi-Fi** frame data and use **MAC addresses** for local delivery.
- Switches operate mainly at this layer.

### 📦 Encapsulation

When data is sent, each layer adds its own header (and sometimes a trailer). This wrapping process is **encapsulation**; the receiver reverses it through **decapsulation**.

```text
Application Data
  -> Transport:    [TCP/UDP header | Data]                    = Segment / Datagram
  -> Internet:     [IP header | Segment]                      = Packet
  -> Network Access: [Frame header | Packet | Frame trailer]  = Frame
  -> Physical medium: bits on the wire / over the air
```

Example — opening a website:
1. **Application:** HTTP request is created; DNS resolves the domain name to an IP address.
2. **Transport:** TCP adds source/destination ports and sequence numbers, forming a segment.
3. **Internet:** IP adds source/destination IP addresses, forming a packet that routers forward.
4. **Network Access:** Ethernet/Wi-Fi adds source/destination MAC addresses, forming a frame for the local link.

### 🔁 TCP/IP vs OSI Comparison

| TCP/IP Model (4 layers) | OSI Model (7 layers) | Notes |
|---|---|---|
| Application | Application + Presentation + Session | TCP/IP combines OSI layers 5–7 |
| Transport | Transport | Same role: TCP/UDP, ports, reliability |
| Internet | Network | IP addressing and routing |
| Network Access | Data Link + Physical | TCP/IP combines OSI layers 1–2 |

- **OSI** is a theoretical reference model (7 layers) useful for learning and troubleshooting.
- **TCP/IP** is the practical model the Internet actually runs on (4 layers).

---

## 💡 What I Learned


---

## 🔥 Progress

```text
Day 3 / 90  [█░░░░░░░░░░░░░░░░░░░]  3.3%
```

- **Completed:** 3 / 90 days
- **Progress:** 3.3%
- **Current streak:** 3 days
- **Phase:** Phase 1: Foundations

---

*Part of my [90-Day Networking Mastery](https://github.com/rrithickroshan/90-day-networking-mastery) journey.*
