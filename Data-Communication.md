# 🌐 Course 6: Data Communication

## Overview
Explores how data is transmitted, encoded, and managed across networks.  
You’ll study protocols, communication media, and the layered architecture (**OSI**, **TCP/IP**).

## Prerequisites
- Basic knowledge of binary and signals  
- Familiarity with operating systems  
- Introductory networking concepts  

## Core Topics
- Transmission media and signal modulation  
- Network topologies and devices  
- Error detection and correction  
- OSI and TCP/IP models  
- Switching and routing fundamentals  

## Recommended Resources
- [Data Communications and Networking – Behrouz Forouzan (PDF)](https://dpvipracollege.in/wp-content/uploads/2023/01/Data-Communications-and-Networking-By-Behrouz-A.Forouzan.pdf)  
- [Data Communications and Network Technologies](https://library.oapen.org/bitstream/20.500.12657/59330/1/978-981-19-3029-4.pdf)

## Common Challenges & How to Handle Them

| Challenge | Strategy |
|---|---|
| Struggling with protocol stack abstraction | Relate OSI layers to real-world apps (e.g., Browser ↔ HTTP ↔ TCP/IP) |
| Remembering acronyms | Use flashcards or spaced repetition |
| Signal encoding confusion | Use visual diagrams and simulation software |


---

## How to Use This File
- Start with Overview and Core Topics.
- Follow the Weekly Roadmap for 6–8 weeks of focused study.
- Complete a lab each week; capture findings with screenshots and short notes.
- Use the Glossary and Resources as quick references.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Core Topics](#core-topics)
- [Recommended Resources](#recommended-resources)
- [Common Challenges & How to Handle Them](#common-challenges--how-to-handle-them)
- [Learning Outcomes](#learning-outcomes)
- [Weekly Roadmap](#weekly-roadmap)
- [Labs and Exercises](#labs-and-exercises)
- [Mini Projects](#mini-projects)
- [Tools](#tools)
- [FAQ](#faq)
- [Glossary](#glossary)
- [Contributing](#contributing)

## Learning Outcomes
By the end you can:
- Explain OSI/TCP‑IP layers and map real protocols to each layer.
- Analyze bandwidth, latency, throughput, and error rates.
- Compare transmission media and encoding schemes.
- Perform basic packet capture and interpret headers with Wireshark.
- Explain routing/switching basics and simple error control.

## Weekly Roadmap
- Week 1: Signals, analog vs digital, sampling, Nyquist/Shannon.
- Week 2: Encoding and modulation (NRZ, Manchester, ASK/FSK/PSK overview).
- Week 3: OSI vs TCP/IP models; encapsulation/decapsulation.
- Week 4: Ethernet, switches, ARP; IP addressing, subnetting basics.
- Week 5: Transport protocols (UDP/TCP), ports, sockets, reliability.
- Week 6: Application protocols: HTTP/HTTPS, DNS, DHCP; performance.
- Week 7: Routing intro (static vs dynamic), NAT, simple ACL concepts.
- Week 8: Wireless basics (Wi‑Fi), security overview, review.

## Labs and Exercises
- Lab 1: Use Wireshark to capture DNS and HTTP requests; identify layers and key headers.
- Lab 2: Subnetting practice: given a /24, design subnets for 3 departments.
- Lab 3: Measure latency and throughput using `ping` and `iperf` on a LAN.
- Lab 4: Simulate a small network in Packet Tracer or GNS3; observe ARP and routing.
- Exercise set: Compute checksum examples; map protocols to OSI layers; decode a TCP three‑way handshake.

## Mini Projects
- Build a simple network map and documentation for a small lab (IP plan, VLANs, addressing policy).
- HTTP performance study: measure impact of caching and compression using browser DevTools.

## Tools
- Packet capture: Wireshark.
- Simulation: Cisco Packet Tracer, GNS3.
- CLI tools: `ping`, `tracert`, `ipconfig`, `netstat`, `nslookup`.

## FAQ
- Q: OSI vs TCP/IP—which to learn?
  A: Learn both mappings; TCP/IP dominates in practice, OSI is useful conceptually.
- Q: How to get hands‑on without hardware?
  A: Use Wireshark on your own machine and Packet Tracer/GNS3 for topology practice.

## Glossary
- MTU: Maximum Transmission Unit; largest frame size on a link.
- RTT: Round‑Trip Time; time for a message to go to destination and back.
- ARP: Address Resolution Protocol; maps IP to MAC on a LAN.
- NAT: Network Address Translation; remaps private to public addresses.

## Contributing
Contribute new Wireshark filters, labs, or diagrams. Ensure screenshots are cropped and anonymized.

> Last updated: 2025-11-12
