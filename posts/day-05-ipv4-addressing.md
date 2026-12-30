# Day 5/90 — IPv4 Addressing

**Date:** 30/12/2026  
**Phase:** Phase 1 — Foundations  
**Topic:** IPv4 Addressing

---

## Tasks

- [x] Understand the structure of an IPv4 address — ✅ Done
- [x] Identify the network and host portions of an IPv4 address — ✅ Done
- [x] Distinguish between private and public IPv4 addresses — ✅ Done
- [x] Recognise the private IPv4 address ranges — ✅ Done
- [x] Recognise special IPv4 addresses, including loopback, APIPA, unspecified and broadcast addresses — ✅ Done

---

## Notes

### IPv4 Structure

- An IPv4 address is a 32-bit logical address used to identify a device on a network.
- It is divided into 4 octets, and each octet contains 8 bits.
- Each octet is written as a decimal number from 0 to 255.
- The four octets are separated by dots, which is known as dotted-decimal notation.
- Example: `192.168.1.10`

### Network and Host Portions

- An IPv4 address consists of a network portion and a host portion.
- The network portion identifies the network to which the device belongs.
- The host portion identifies the specific device within that network.
- The subnet mask, or CIDR prefix length, determines where the network portion ends and the host portion begins.
- Devices on the same network share the same network portion.

### Private IPv4 Addresses

Private IPv4 addresses are used within local networks and are not routable on the public internet. The private ranges are:

| Range | CIDR |
| --- | --- |
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` |

### Public IPv4 Addresses

- A public IPv4 address is globally routable on the internet.
- Public addresses must be unique on the internet.
- They are generally assigned by an internet service provider (ISP).

### Special IPv4 Addresses

- **Loopback — `127.0.0.1`:** Used to test the local device itself; traffic sent to this address does not leave the device. The `127.0.0.0/8` range is reserved for loopback.
- **APIPA / link-local — `169.254.0.0/16`:** Automatically self-assigned by a device when it cannot obtain an address, such as when DHCP is unavailable. An APIPA address can indicate a DHCP problem.
- **Unspecified — `0.0.0.0`:** Represents an unspecified or unknown address. It is also used to represent all IPv4 addresses, such as in a default route (`0.0.0.0/0`).
- **Broadcast — `255.255.255.255`:** The limited broadcast address, used to send traffic to all devices on the local network. A directed broadcast address has all host bits set to 1 for a specific network.

---

## What I Learned

---

## Progress

- **Progress:** 5/90 (5.6%)
- **Current streak:** 5 days
