# Protocols and Servers 2 — Lab Notes

Study notes covering cleartext protocol analysis, encrypted DNS, remote administration, secure file transfers, and online authentication testing from the **Protocols and Servers 2** lab (`Jr Penetration Tester` › `Network Reconnaissance`).

![Protocols and Servers 2 Lab Overview](Screenshot%202026-12-31%20235006.jpg)

> **Note:** Lab-specific credentials, final answers, and sensitive strings have been replaced with `[REDACTED]` to keep the focus strictly on methodology and concepts. Make sure all screenshot files listed below are placed in the same directory as this `README.md` (or update the paths accordingly) so they render properly on GitHub.

---

## Table of Contents

- [Network Protocols & Traffic Analysis](#network-protocols--traffic-analysis)
  - [Packet Capture Filtering (Telnet)](#packet-capture-filtering-telnet)
  - [Display Filtering (IMAP)](#display-filtering-imap)
  - [Network Monitoring & Interception Tooling](#network-monitoring--interception-tooling)
  - [Encrypted DNS](#encrypted-dns)
- [Remote Access & System Enumeration](#remote-access--system-enumeration)
  - [SSH Session Establishment](#ssh-session-establishment)
  - [Kernel Version Enumeration](#kernel-version-enumeration)
- [File Transfers](#file-transfers)
  - [Copying Files Over SSH (`scp`)](#copying-files-over-ssh-scp)
- [Service Enumeration & Authentication Testing](#service-enumeration--authentication-testing)
  - [Dictionary-Based Login Testing (IMAP)](#dictionary-based-login-testing-imap)
- [Screenshot Index](#screenshot-index)

---

## Network Protocols & Traffic Analysis

### Packet Capture Filtering (Telnet)
* **Concept:** Telnet (TCP port 23) transmits data in cleartext, making targeted packet captures useful for inspecting unencrypted sessions.
* **Command:**
  ```bash
  sudo tcpdump port 23
  ```
* **Purpose:** Runs `tcpdump` with elevated privileges and applies a Berkeley Packet Filter (`port 23`) to capture only Telnet traffic.
* **Lab Answer:** `[REDACTED]`

### Display Filtering (IMAP)
* **Concept:** Wireshark display filters narrow down captured packet streams to a specific application-layer protocol for inspection.
* **Filter:** `imap`
* **Purpose:** Displays only IMAP mail protocol traffic in the Wireshark view.
* **Lab Answer:** `[REDACTED]`

![Packet Capture and Wireshark Display Filters](Screenshot%202026-12-31%20235322.png)

### Network Monitoring & Interception Tooling
* **Ettercap:** Supports multiple interface modes for network analysis and inspection; lab reference count: `[REDACTED]`.
* **Bettercap:** Supports multiple invocation modes depending on workflow requirements; lab reference count: `[REDACTED]`.

![Ettercap and Bettercap Questions](Screenshot%202026-12-31%20235458.png)

### Encrypted DNS
* **Concept:** DNS over TLS wraps DNS queries inside a TLS connection to prevent eavesdropping and tampering on the wire.
* **Lab Answer:** `[REDACTED]` (three-letter acronym)

![Encrypted DNS over TLS Question](Screenshot%202026-12-31%20235556.png)

---

## Remote Access & System Enumeration

### SSH Session Establishment
* **Concept:** Secure Shell (SSH) provides encrypted remote command execution and replaces cleartext remote shells such as Telnet.
* **Command:**
  ```bash
  ssh mark@10.49.188.158
  ```
* **Purpose:** Connects to the remote host as user `mark` over SSH, verifies the host key fingerprint on first connection, and prompts for authentication (`[REDACTED]`).

![SSH Connection and Remote System Login](Screenshot%202026-12-31%20235833.jpg)

### Kernel Version Enumeration
* **Command:**
  ```bash
  uname -r
  ```
* **Purpose:** Prints the running Linux kernel release string for system auditing and compatibility checks.
* **Lab Answer:** `[REDACTED]`

![Kernel Release Enumeration with uname -r](Screenshot%202026-12-31%20235845.png)

---

## File Transfers

### Copying Files Over SSH (`scp`)
* **Concept:** `scp` transfers files between local and remote hosts using SSH for transport encryption.
* **Command:**
  ```bash
  scp mark@10.49.188.158:/home/mark/book.txt ~/
  ```
* **Purpose:** Downloads `book.txt` from the remote user's home directory into the local home directory (`~/`) and reports transfer progress and size.
* **Lab Answer:** `[REDACTED]` (download size)

![Secure Copy Transfer with scp](Screenshot%202027-01-01%20000033.png)

---

## Service Enumeration & Authentication Testing

### Dictionary-Based Login Testing (IMAP)
* **Concept:** Testing authentication endpoints against wordlists demonstrates the risk of weak or guessable passwords on network services such as IMAP (TCP port 143).
* **Command:**
  ```bash
  hydra -l lazie -P /usr/share/wordlists/rockyou.txt 10.49.188.158 imap
  ```
* **Purpose:** Uses THC-Hydra to test candidate passwords from `rockyou.txt` against the `lazie` account on the target's IMAP service.
* **Result:** Valid credential pair identified; password `[REDACTED]`.

![IMAP Authentication Testing with Hydra](Screenshot%202027-01-01%20000352.jpg)

---

## Screenshot Index

| # | Filename | Topic |
|---|---|---|
| 1 | `Screenshot 2026-12-31 235006.jpg` | Protocols and Servers 2 Lab Overview |
| 2 | `Screenshot 2026-12-31 235322.png` | `tcpdump` Telnet filter & Wireshark IMAP display filter |
| 3 | `Screenshot 2026-12-31 235458.png` | Ettercap interfaces & Bettercap invocation modes |
| 4 | `Screenshot 2026-12-31 235556.png` | DNS over TLS (`DoT`) overview question |
| 5 | `Screenshot 2026-12-31 235833.jpg` | SSH login to remote host |
| 6 | `Screenshot 2026-12-31 235845.png` | Kernel release check with `uname -r` |
| 7 | `Screenshot 2027-01-01 000033.png` | File download over SSH using `scp` |
| 8 | `Screenshot 2027-01-01 000352.jpg` | IMAP dictionary attack using Hydra |
