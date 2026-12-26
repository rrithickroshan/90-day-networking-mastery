# Day 1 — Networking Fundamentals

![Day](https://img.shields.io/badge/Day-1%2F90-blue) ![Progress](https://img.shields.io/badge/Progress-1.1%25-brightgreen) ![Streak](https://img.shields.io/badge/Streak-1%20day-orange) ![Status](https://img.shields.io/badge/Status-Done-success)

| Field | Detail |
| --- | --- |
| **Day** | Day 1 of 90 |
| **Date** | 26/12/2026 |
| **Phase** | Phase 1 — Foundations |
| **Topic** | Networking Fundamentals |
| **Status** | ✅ Done |
| **Progress** | 1 / 90 (1.1%) |
| **Streak** | 1 day |
| **Author** | Rithick Roshan R. |
| **Tracker** | [90-Day Networking Mastery Tracker](https://docs.google.com/spreadsheets/d/1qXLDsG3n33akSagkuQlYXMuD01EeykJD8iTglLpYLdg/edit) |

---

## 🎯 Objectives

- Understand what a computer network is and why networks exist.
- Distinguish LAN, WAN, MAN and PAN, and identify common topologies.
- Explain the roles of key devices: hubs, switches, routers and access points.
- Outline the OSI and TCP/IP models and where common protocols sit.
- Use basic connectivity tools to verify a working network.

---

## ✅ Tasks — All Done

- [x] **Read (20 min)** — Read networking fundamentals: network types, topologies and core devices.
- [x] **Redraw (25 min)** — Redrew a LAN topology and the OSI vs TCP/IP model from memory.
- [x] **Lab (50 min)** — Completed a hands-on lab identifying devices, checking IP configuration and testing connectivity.
- [x] **Quiz (15 min)** — Completed the Day 1 recall quiz on fundamentals without notes.
- [x] **Notes (10 min)** — Wrote these notes and updated the repository and tracking sheet.

**All Day 1 tasks are complete.**

---

## ⏱️ Daily Method

| Block | Time | Status |
| --- | ---: | --- |
| 📖 Read | 20 min | ✅ Done |
| ✏️ Redraw | 25 min | ✅ Done |
| 🧪 Lab | 50 min | ✅ Done |
| ❓ Quiz | 15 min | ✅ Done |
| 📝 Notes | 10 min | ✅ Done |
| **Total** | **120 min** | **✅ Done** |

---

## 📝 Key Notes

### What is a network?

A network connects devices so they can share data and resources. Every network is built from end devices, intermediary devices and transmission media, governed by protocols that define how communication happens.

### Network types

- **LAN** — a local area network covering a small area such as a home or office.
- **WAN** — a wide area network spanning large distances, often via a service provider.
- **MAN** — a metropolitan area network covering a city or campus.
- **PAN** — a personal area network around an individual, such as Bluetooth devices.

### Core devices

| Device | Role |
| --- | --- |
| Hub | Repeats signals to all ports (legacy, Layer 1) |
| Switch | Forwards frames by MAC address within a LAN (Layer 2) |
| Router | Forwards packets by IP address between networks (Layer 3) |
| Access Point | Connects wireless clients to a wired network |
| Firewall | Filters traffic according to security rules |

### Models at a glance

- **OSI model (7 layers):** Physical, Data Link, Network, Transport, Session, Presentation, Application.
- **TCP/IP model (4 layers):** Network Access, Internet, Transport, Application.

### Connectivity checks used in the lab

```bash
ipconfig        # Windows: view IP configuration (ifconfig / ip a on Linux)
ping <host>     # Test reachability and round-trip time
tracert <host>  # Windows: trace the path (traceroute on Linux)
```

---

## 💡 Key Takeaways

1. Networks exist to share data and resources reliably and securely.
2. Switches move traffic inside a LAN; routers move traffic between networks.
3. Layered models (OSI / TCP/IP) make troubleshooting systematic — start at the physical layer and work up.
4. `ping` and IP-configuration checks are the first tools for verifying connectivity.

---

## 📈 Progress

**Status: ✅ Done · Day 1 / 90 · Progress: 1.1% · Streak: 1 day**

⬅️ Back to the [README](../README.md) · 📊 [Tracking sheet](https://docs.google.com/spreadsheets/d/1qXLDsG3n33akSagkuQlYXMuD01EeykJD8iTglLpYLdg/edit)
