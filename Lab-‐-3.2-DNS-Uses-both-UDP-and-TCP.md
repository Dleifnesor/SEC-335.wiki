# Assignment 3.2 - DNS Uses both UDP and TCP

## Overview
This assignment explores the dual-protocol nature of DNS, demonstrating when DNS uses UDP versus TCP for different types of queries and operations.

---

## Initial Setup

**Task:** Configure nmap to scan both TCP and UDP port 53 on target 10.0.5.22

Run nmap against 10.0.5.22 in such a way that both tcp/53 and udp/53 are checked. Provide a screenshot of your command and output similar to the screenshot below.

**Command:**
```bash
sudo nmap -sU -sT -p 53 10.0.5.22
```

**Alternative (faster):**
```bash
sudo nmap -sS -sU -p 53 10.0.5.22
```

**Wireshark Configuration:**
- Create a capture filter for port 53 on interface wg0
- **Capture Filter:** `port 53`
- **Note:** This is a capture filter, not a display filter

---

## Deliverable 1: DNS Query Using UDP

**Objective:** Demonstrate standard DNS resolution using UDP protocol

**Steps:**
1. Start Wireshark capture on wg0 with port 53 capture filter
2. Run nslookup against 10.0.5.21 using DNS server 10.0.5.22
3. Capture traffic showing UDP protocol usage

**Command:**
```bash
nslookup 10.0.5.21 10.0.5.22
```

**Requirements:**
- Screenshot showing the nslookup command
- Screenshot showing captured traffic indicating protocol is UDP
- Traffic should be similar to reference screenshot

---

## Deliverable 2: DNS Query Using TCP

**Objective:** Force DNS to use TCP protocol instead of default UDP

**Steps:**
1. Continue Wireshark capture on wg0 (port 53)
2. Modify nslookup command to force TCP usage
3. Repeat the lookup against 10.0.5.21 using DNS server 10.0.5.22
4. Capture new packets showing TCP protocol

**Command:**
```bash
nslookup -vc 10.0.5.21 10.0.5.22
```

**Alternative (Interactive Mode):**
```bash
nslookup
> server 10.0.5.22
> set vc
> 10.0.5.21
```

**Requirements:**
- Screenshot showing the modified nslookup command
- Screenshot showing new packets using TCP protocol
- Demonstration of why UDP is more efficient than TCP for standard queries

---

## Deliverable 3: Zone Transfer Using TCP

**Objective:** Demonstrate that DNS zone transfers use TCP protocol

**Steps:**
1. Change Wireshark capture to monitor eth0 interface
2. Use the same port 53 capture filter
3. Repeat the zone transfer from zonetransfer.me (from Activity 3.1)
4. Capture and display the TCP stream of this transfer

**Command:**
```bash
dig axfr @nsztm1.digi.ninja zonetransfer.me
```

**Alternative with host:**
```bash
host -l zonetransfer.me nsztm1.digi.ninja
```

**Requirements:**
- Screenshot showing the TCP stream of the zone transfer
- Confirmation that zone transfers use TCP (not UDP)

**Note:** Zone transfers always use TCP due to the larger amount of data being transmitted.

---

## Key Concepts

- **UDP (Port 53):** Used for standard DNS queries - fast, connectionless
- **TCP (Port 53):** Used for zone transfers and queries exceeding 512 bytes - reliable, connection-oriented
- **Zone Transfers:** Always use TCP due to data size and reliability requirements

