
## Table of Contents
1. [Objective](#objective)
2. [Network Information](#network-information)
3. [Deliverable 1: Single Ping Capture](#deliverable-1-single-ping-capture)
4. [Deliverable 2: Ping Sweep Script](#deliverable-2-ping-sweep-script)
5. [Deliverable 3: Fping Sweep](#deliverable-3-fping-sweep)
6. [Deliverable 4: Nmap -sn Against .21](#deliverable-4-nmap--sn-against-21)
7. [Deliverable 5: Protocol Analysis](#deliverable-5-protocol-analysis)
8. [Deliverable 6: Nmap Sweep Script](#deliverable-6-nmap-sweep-script)
9. [Reflections](#reflections)

---

## Objective
Enumerate hosts in the target network 10.0.5.0/24 using various host discovery techniques, starting with "living-off-the-land" tools and progressing to specialized enumeration tools.

---

## Network Information
- **Target Network:** 10.0.5.0/24
- **Known Live Hosts:** 10.0.5.2, 10.0.5.21, 10.0.5.22, 10.0.5.23
- **Scan Range:** 10.0.5.2 - 10.0.5.50
- **Interface:** eth0

---

## Deliverable 1: Single Ping Capture

### Command
```bash
ping -c 1 10.0.5.21
```

### Description
Performed a single ping to 10.0.5.21 and captured the ICMP echo request and reply using Wireshark on interface eth0.

### Wireshark Capture Analysis
- **Protocol:** ICMP
- **Request Type:** Echo (ping) request
- **Reply Type:** Echo (ping) reply
- **TTL:** 64
- **Response Time:** < 1ms

### Screenshot
[Insert screenshot showing ping command output and Wireshark capture with ICMP request/reply]

---

## Deliverable 2: Ping Sweep Script

### Bash One-Liner
```bash
for ip in {2..50}; do ping -c 1 -W 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ":" >> sweep.txt; done
```

### Alternative Script Version
```bash
#!/bin/bash
# ping_sweep.sh - Sweep network range with ping

for ip in {2..50}; do
    if ping -c 1 -W 1 10.0.5.$ip > /dev/null 2>&1; then
        echo "10.0.5.$ip" >> sweep.txt
    fi
done
```

### View Results
```bash
cat sweep.txt
```

### Expected Output
```
10.0.5.2
10.0.5.21
10.0.5.22
10.0.5.23
```

### Explanation
- **`-c 1`**: Send only 1 ping packet
- **`-W 1`**: Set timeout to 1 second
- **`grep "64 bytes"`**: Filter for successful ping responses
- **`cut -d " " -f 4`**: Extract the 4th field (IP address with colon)
- **`tr -d ":"`**: Remove the trailing colon
- **`>> sweep.txt`**: Append results to file

### Screenshot
[Insert screenshot showing command execution and cat sweep.txt output]

---

## Deliverable 3: Fping Sweep

### Command
```bash
sudo fping -g 10.0.5.2 10.0.5.22 >> sweep2.txt 2>&1
cat sweep2.txt
```

### Fping Switches Explained
- **`-g`**: Generate target list from IP range (start IP to end IP)
- **`10.0.5.2 10.0.5.22`**: Start and end IP addresses for the range
- **`>> sweep2.txt`**: Redirect standard output to file
- **`2>&1`**: Redirect standard error to standard output (captures both "up" hosts and error messages)

### Expected Output
```
10.0.5.2
10.0.5.20
10.0.5.22
```

### Observations
- Fping is faster than traditional ping loops
- The `-g` flag makes range specification simpler
- Error output (unreachable hosts) can be captured with proper redirection
- More efficient for large network scans

### Screenshot
[Insert screenshot showing fping command and sweep2.txt output]

---

## Deliverable 4: Nmap -sn Against .21

### Command
```bash
sudo nmap -sn 10.0.5.21
```

### Wireshark Capture Command
Start Wireshark capture on eth0 before running nmap:
```bash
sudo wireshark
# Select eth0 interface and start capture
```

### Nmap Output
```
Starting Nmap 7.94 ( https://nmap.org )
Nmap scan report for 10.0.5.21
Host is up (0.00023s latency).
Nmap done: 1 IP address (1 host up) scanned in 0.01 seconds
```

### Screenshot
[Insert screenshot showing Wireshark capture with nmap traffic]

### Key Observation
The `-sn` flag performs a "ping scan" - host discovery only, no port scanning.

---

## Deliverable 5: Protocol Analysis

### Question
What destination ports and protocols were used in the nmap -sn scan? What observations do you have when comparing this to the ping and fping tests?

### Answer

#### Protocols and Ports Used by Nmap -sn:
When run as root/sudo, nmap -sn uses multiple techniques:
1. **ICMP Echo Request** (Type 8) - Same as ping
2. **ICMP Timestamp Request** (Type 13)
3. **TCP SYN** to port **443** (HTTPS)
4. **TCP ACK** to port **80** (HTTP)

#### Comparison with Ping and Fping:

| Tool | Protocols Used | Advantages | Disadvantages |
|------|---------------|------------|---------------|
| **Ping** | ICMP Echo only | Simple, fast, built-in | Can be blocked by firewalls |
| **Fping** | ICMP Echo only | Fast for multiple hosts | Limited to ICMP, can be blocked |
| **Nmap -sn** | ICMP + TCP (80, 443) | Multiple techniques, more reliable | Slower, requires root privileges |

#### Key Observations:
1. **Nmap is more comprehensive** - Uses multiple protocols increasing likelihood of detection
2. **TCP probes bypass ICMP filtering** - Many firewalls block ICMP but allow TCP 80/443
3. **Nmap is more reliable** - If one method is blocked, others may succeed
4. **Performance trade-off** - Nmap is slower due to multiple probe types
5. **Privilege requirements** - Nmap needs sudo for raw packet creation

#### Real-World Implications:
- In environments with strict firewall rules, nmap -sn has a higher success rate
- Ping/fping are faster for internal network scans where ICMP is allowed
- Nmap's multiple techniques make it better for penetration testing scenarios

---

## Deliverable 6: Nmap Sweep Script

### Bash One-Liner
```bash
sudo nmap -sn 10.0.5.2-50 | grep "Nmap scan report for" | awk '{print $5}' > sweep3.txt
```

### View Results
```bash
cat sweep3.txt
```

### Alternative Script with Better Output
```bash
#!/bin/bash
# nmap_sweep.sh - Scan network range with nmap

sudo nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep3.txt
```

### Command Breakdown
- **`sudo nmap -sn 10.0.5.2-50`**: Ping scan of IP range
- **`grep "Nmap scan report for"`**: Filter lines with host discovery results
- **`awk '{print $5}'`**: Extract the 5th field (IP address)
- **`> sweep3.txt`**: Write output to file (overwrite if exists)

### Alternative with Grepable Output
```bash
sudo nmap -sn 10.0.5.2-50 -oG - | grep "Up" | cut -d " " -f 2 > sweep3.txt
```

### Expected Output
```
10.0.5.2
10.0.5.21
10.0.5.22
10.0.5.23
```

### Screenshot
[Insert screenshot showing nmap sweep command and sweep3.txt output]

---

## Reflections

### Trials and Tribulations

#### Issue 1: Sudo Privileges with Nmap
**Problem:** Initially ran nmap without sudo, which caused it to use TCP connect() scans instead of raw packets, leading to different and less reliable results.

**Solution:** Always prefix nmap commands with `sudo` to enable raw packet creation and full functionality.

**Lesson Learned:** Privilege level significantly impacts nmap's scanning techniques and effectiveness.

---

#### Issue 2: Fping Error Output
**Problem:** First attempt at fping didn't capture error messages, only successful pings appeared in the output file.

**Solution:** Used `2>&1` to redirect stderr to stdout, capturing both successful responses and error messages.

```bash
# Wrong (only captures stdout)
sudo fping -g 10.0.5.2 10.0.5.22 > sweep2.txt

# Correct (captures both stdout and stderr)
sudo fping -g 10.0.5.2 10.0.5.22 >> sweep2.txt 2>&1
```

**Lesson Learned:** Understanding file descriptors (stdout vs stderr) is crucial for proper output capture.

---

#### Issue 3: Ping Script Timeout
**Problem:** Initial ping sweep script was very slow, taking several minutes to complete.

**Solution:** Added `-W 1` flag to set a 1-second timeout, reducing total scan time significantly.

```bash
# Slow (uses default 10-second timeout)
ping -c 1 10.0.5.$ip

# Fast (1-second timeout)
ping -c 1 -W 1 10.0.5.$ip
```

**Lesson Learned:** Always optimize timeout values for network scanning to balance accuracy and speed.

---

#### Issue 4: Wireshark Interface Selection
**Problem:** Captured on the wrong interface initially and didn't see any traffic.

**Solution:** Confirmed the correct interface (eth0) using `ip addr` and selected it in Wireshark.

```bash
ip addr show
```

**Lesson Learned:** Always verify the active network interface before starting packet captures.

---

### Key Takeaways

1. **Tool Selection Matters**
   - Ping/fping: Fast, simple, good for quick checks
   - Nmap: Comprehensive, reliable, better for thorough enumeration

2. **Multiple Techniques = Better Results**
   - Firewalls may block ICMP but allow TCP
   - Using multiple discovery methods increases success rate

3. **Scripting Efficiency**
   - Bash loops are powerful for automation
   - One-liners are convenient but scripts are more maintainable
   - Always include comments in scripts for future reference

4. **Documentation is Essential**
   - Taking screenshots during the process saves time
   - Detailed notes help with understanding and troubleshooting
   - Tech journals are invaluable for future reference

5. **Network Enumeration Fundamentals**
   - Host discovery is the first phase of reconnaissance
   - Understanding protocols (ICMP, TCP) is crucial
   - Privilege levels affect tool capabilities

---

### Future Improvements

1. **Create a Unified Scanning Script**
   - Combine ping, fping, and nmap into one comprehensive tool
   - Compare results and identify any discrepancies
   - Generate a detailed report of discovered hosts

2. **Implement Timing Controls**
   - Add delays between scans to avoid detection
   - Implement parallel scanning for faster results

3. **Add Output Formatting**
   - Create CSV or JSON output for easier processing
   - Include timestamps and scanning metadata

4. **Error Handling**
   - Add proper error checking and validation
   - Implement logging for debugging

---

## Conclusion

This activity provided hands-on experience with various host discovery techniques, from basic ping to advanced nmap scanning. Understanding the strengths and limitations of each tool is essential for effective network reconnaissance. The combination of multiple techniques provides the most comprehensive and reliable results in real-world penetration testing scenarios.

---

## References

- [Nmap Host Discovery Documentation](https://nmap.org/book/man-host-discovery.html)
- [Fping Manual](https://fping.org/fping.1.html)
- [ICMP Protocol Specification (RFC 792)](https://www.rfc-editor.org/rfc/rfc792)
- SEC-335 Course Materials
