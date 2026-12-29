# Day 4 / 90 — MAC Address & Ethernet

**Date:** 29/12/2026
**Phase:** Phase 1 — Foundations (Days 1–10)
**Topic:** MAC Address & Ethernet
**Status:** ✅ Done
**Progress:** 4 / 90 days (4.4%) · **Streak:** 4 days

```text
Progress: █░░░░░░░░░░░░░░░░░░░ 4.4% (Day 4 of 90)
```

---

## 📚 What I Learned

---

## 📝 Topic Notes

### MAC address

- A MAC (Media Access Control) address is the Layer 2 hardware address of a network interface, used to deliver frames on the local network.
- It is **48 bits** long, written as 12 **hexadecimal** digits, usually in six pairs separated by colons or hyphens, e.g. `00:1A:2B:3C:4D:5E`.
- The first 24 bits (first three pairs) are the **OUI** (Organizationally Unique Identifier), assigned to the manufacturer; the last 24 bits are assigned by the manufacturer to that interface.
- A burned-in MAC address is intended to be globally unique, but it only has to be unique on the local segment to work, and it can often be changed in software.

### Unicast, multicast and broadcast

| Type | Destination | Meaning |
| --- | --- | --- |
| Unicast | One specific MAC address | Frame is for a single interface |
| Multicast | A group MAC address (first octet's least significant bit = 1) | Frame is for a group of interested interfaces |
| Broadcast | `FF:FF:FF:FF:FF:FF` | Frame is for every interface on the local segment |

### Ethernet frame

An Ethernet frame carries a packet across one local link:

| Field | Size | Purpose |
| --- | --- | --- |
| Preamble / SFD | 8 bytes | Synchronisation and start-of-frame marker |
| Destination MAC | 6 bytes | Who the frame is for on this segment |
| Source MAC | 6 bytes | Who sent the frame |
| EtherType / Length | 2 bytes | Protocol carried (e.g. `0x0800` IPv4, `0x0806` ARP, `0x86DD` IPv6), or payload length |
| Payload | 46–1500 bytes | The packet/data being carried (padded if too short) |
| FCS | 4 bytes | Frame Check Sequence (CRC) to detect corruption |

### How a switch uses MAC addresses

- A switch builds a **MAC address table** (CAM table) by learning the **source** MAC address of each incoming frame and the port it arrived on.
- For a known unicast destination, the switch forwards the frame only out of the port recorded for that MAC address.
- For an unknown unicast, multicast or broadcast destination, the switch **floods** the frame out of all ports except the one it arrived on.
- Table entries age out after a period of inactivity, so the table follows devices that move.

### Link to ARP

- IP addresses identify a host end to end, but Ethernet delivery on the local segment needs a MAC address.
- **ARP** (Address Resolution Protocol) maps a local IPv4 address to a MAC address: a broadcast ARP request asks "who has this IP?", and the owner replies with its MAC address, which is then cached.
- To reach a host on another network, the frame's destination MAC is the default gateway's MAC address, while the packet's destination IP stays the final host.

---

## ✅ Daily Tasks

| Task | Time | Done |
| --- | --- | --- |
| 📖 Read | 20 min | ✅ TRUE |
| ✏️ Redraw | 25 min | ✅ TRUE |
| 🧪 Lab | 50 min | ✅ TRUE |
| ❓ Quiz | 15 min | ✅ TRUE |
| 📝 Notes | 10 min | ✅ TRUE |

**All tasks: TRUE — Done**

---

## 🔗 Tracking

- **Progress:** 4 / 90 (4.4%)
- **Streak:** 4 days
- Previous: [Day 03 — TCP/IP Model](day-03-tcp-ip-model.md)
