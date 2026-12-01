---
title: "Getting Started with Cybersecurity: A Developer's Path"
description: "Notes from my journey into cybersecurity - tools, concepts, and learning resources that helped me understand the fundamentals."
pubDate: 2024-01-15
updatedDate: 2024-01-20
tags: ["cybersecurity", "learning", "linux", "networking"]
draft: false
---

# Getting Started with Cybersecurity: A Developer's Path

When I first started exploring cybersecurity, the amount of information was overwhelming. This post documents the path that worked for me — the tools, concepts, and resources that built a practical foundation.

## The Mindset Shift

Coming from software development, the biggest adjustment wasn't learning new tools — it was changing how I think about systems. Instead of asking "how do I build this?", I started asking "how does this break?"

## Essential Foundations

### Linux & Command Line
You cannot do cybersecurity without being comfortable in Linux. I spent the first month living in a terminal:

```bash
# Daily drivers
tmux + vim + man pages
htop, netstat, ss, lsof
journalctl, dmesg, strace
```

### Networking Fundamentals
Understanding how data moves is non-negotiable:

- **TCP/IP Model** — not just memorizing layers, but understanding what happens at each
- **DNS, DHCP, HTTP/HTTPS** — the protocols everything runs on
- **Wireshark** — seeing traffic in real-time changed everything

### Core Concepts
- CIA Triad (Confidentiality, Integrity, Availability)
- Threat modeling (STRIDE)
- Attack surfaces and vectors
- Defense in depth

## Learning Resources That Worked

| Resource | Type | Why It Helped |
|----------|------|---------------|
| **Practical Malware Analysis** | Book | Hands-on RE with real samples |
| **Network Security Essentials** (Stallings) | Textbook | Academic foundation |
| **TryHackMe / Hack The Box** | Platforms | Safe, guided practice |
| **Linux Journey** | Interactive | Filled sysadmin gaps |
| **OWASP Top 10** | Reference | Web app security baseline |

## My Current Focus Areas

1. **Binary Exploitation** — buffer overflows, ROP, heap exploitation
2. **Network Security** — IDS/IPS, traffic analysis, protocol vulnerabilities
3. **Web Application Security** — OWASP categories, API security
4. **Reverse Engineering** — Ghidra, static/dynamic analysis

## What's Next

I'm currently working through:
- `pwn.college` modules for exploitation fundamentals
- Building a home lab with Proxmox for network experiments
- Contributing to open-source security tools

---

*This is a living document. I'll update it as I progress. Feel free to reach out if you're on a similar path — happy to share notes or resources.*