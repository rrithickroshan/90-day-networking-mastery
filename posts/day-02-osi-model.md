# Day 2 — OSI Model

![Day](https://img.shields.io/badge/Day-2%2F90-blue) ![Progress](https://img.shields.io/badge/Progress-2.2%25-brightgreen) ![Streak](https://img.shields.io/badge/Streak-2%20days-orange) ![Status](https://img.shields.io/badge/Status-Done-success)

| Field | Detail |
|---|---|
| **Day** | Day 2 of 90 |
| **Date** | 27/12/2026 |
| **Phase** | Phase 1 — Foundations |
| **Topic** | OSI Model |
| **Status** | ✅ Done |
| **Progress** | 2 / 90 (2.2%) |
| **Streak** | 2 days |
| **Author** | Rithick Roshan R. |
| **Tracker** | [90-Day Networking Mastery Tracker](https://docs.google.com/spreadsheets/d/1qXLDsG3n33akSagkuQlYXMuD01EeykJD8iTglLpYLdg/edit) |

---

## 🎯 Objectives

- Name the seven layers of the OSI model in order, from Layer 1 to Layer 7.
- Describe the main function of each layer and give example protocols or devices.
- Explain encapsulation and de-encapsulation as data moves through the layers.
- Map the OSI model to the TCP/IP model.
- Use the OSI model as a framework for troubleshooting network problems layer by layer.

---

## ✅ Tasks — All Done

- [x] **Read (20 min)** — Read about the OSI model: its seven layers, their functions and example protocols.
- [x] **Redraw (25 min)** — Redrew the OSI model diagram and the encapsulation flow from memory.
- [x] **Lab (50 min)** — Completed a hands-on lab identifying which OSI layer common protocols and devices operate at.
- [x] **Quiz (15 min)** — Completed the Day 2 recall quiz on the OSI model without notes.
- [x] **Notes (10 min)** — Wrote these notes and updated the repository.

> All Day 2 tasks are complete.

---

## ⏱️ Daily Method

| Block | Time | Status |
|---|---|---|
| 📖 Read | 20 min | ✅ Done |
| ✏️ Redraw | 25 min | ✅ Done |
| 🧪 Lab | 50 min | ✅ Done |
| ❓ Quiz | 15 min | ✅ Done |
| 📝 Notes | 10 min | ✅ Done |
| **Total** | **120 min** | ✅ Done |

---

## 📝 Key Notes

### What is the OSI model?

The OSI (Open Systems Interconnection) model is a conceptual framework that divides network communication into seven layers. Each layer has a specific job and communicates with the layers directly above and below it. It is a reference model for understanding, designing and troubleshooting networks, rather than a protocol itself.

### The 7 layers

| Layer | Name | Main function | Examples |
|---|---|---|---|
| 7 | Application | Provides network services directly to applications | HTTP, HTTPS, DNS, FTP, SMTP |
| 6 | Presentation | Translates, encrypts and compresses data | TLS/SSL, JPEG, ASCII |
| 5 | Session | Establishes, manages and ends sessions between applications | NetBIOS, RPC |
| 4 | Transport | End-to-end delivery, segmentation and flow control | TCP, UDP |
| 3 | Network | Logical addressing and routing between networks | IP, ICMP, routers |
| 2 | Data Link | Framing, MAC addressing and delivery within a LAN | Ethernet, switches, MAC addresses |
| 1 | Physical | Transmits raw bits over the medium | Cables, hubs, signals, connectors |

Memory aid (Layer 1 to 7): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way — Physical, Data Link, Network, Transport, Session, Presentation, Application.

### Encapsulation and de-encapsulation

- As data travels **down** the layers on the sending device, each layer adds its own header (and sometimes a trailer). This is **encapsulation**.
- The data unit changes name at each layer: data (Layers 7–5) → segment (Layer 4) → packet (Layer 3) → frame (Layer 2) → bits (Layer 1).
- On the receiving device, data travels **up** the layers and each layer removes and reads its header. This is **de-encapsulation**.

### OSI vs TCP/IP

| OSI layers | TCP/IP layer |
|---|---|
| Application, Presentation, Session (7–5) | Application |
| Transport (4) | Transport |
| Network (3) | Internet |
| Data Link, Physical (2–1) | Network Access |

### Troubleshooting with the OSI model

A layered approach makes troubleshooting systematic: check the physical layer first (cables, power, link lights), then data link (switch ports, MAC addresses), then network (IP addressing, routing), and work upward to transport and application services.

---

## 📈 Progress

**Status: ✅ Done · Day 2 / 90 · Progress: 2.2% · Streak: 2 days**

⬅️ Back to the [README](../README.md) · 📊 [Tracking sheet](https://docs.google.com/spreadsheets/d/1qXLDsG3n33akSagkuQlYXMuD01EeykJD8iTglLpYLdg/edit)
