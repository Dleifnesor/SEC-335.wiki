
## Table of Contents

1. [Deliverable 1: TCP Handshake with Bash](#deliverable-1-tcp-handshake-with-bash)
2. [Deliverable 2: Port Scanning Script](#deliverable-2-port-scanning-script)
3. [Deliverable 3: /dev/tcp Explanation](#deliverable-3-devtcp-explanation)
4. [Deliverable 4: Nmap Default Scan](#deliverable-4-nmap-default-scan)
5. [Deliverable 5: Open Port Analysis](#deliverable-5-open-port-analysis)
6. [Deliverable 6: Nmap with and without sudo](#deliverable-6-nmap-with-and-without-sudo)
7. [Deliverable 7: Nmap with -Pn Flag](#deliverable-7-nmap-with--pn-flag)
8. [Deliverable 8: Source Code Links](#deliverable-8-source-code-links)

---

## Deliverable 1: TCP Handshake with Bash

### Objective
Capture a TCP handshake using bash and Wireshark to observe the setup and teardown of a TCP connection.

### Command Used
```bash
echo > /dev/tcp/10.0.5.31/80
```

### Wireshark Configuration
- **Display Filter:** `tcp.port == 80`
- **Target:** 10.0.5.31:80
- **Additional Filter (if needed):** `ip.addr == 10.0.5.31`

### Expected Results
The capture should show:
1. **TCP Handshake (3-way):**
   - SYN → (Client to Server)
   - SYN/ACK ← (Server to Client)
   - ACK → (Client to Server)

2. **Data Transfer:**
   - PSH/ACK packets

3. **Connection Teardown (4-way):**
   - FIN/ACK → (Client initiating close)
   - ACK ← (Server acknowledging)
   - FIN/ACK ← (Server closing)
   - ACK → (Client acknowledging)

### Screenshot Placeholder
```
[INSERT SCREENSHOT HERE]
- Show Wireshark capture with TCP flags visible
- Highlight SYN, SYN/ACK, ACK for handshake
- Highlight FIN, FIN/ACK for teardown
```

### Analysis
The TCP flags during the connection lifecycle:
- **SYN:** Synchronize sequence numbers (connection initiation)
- **ACK:** Acknowledgment of received packets
- **PSH:** Push data to application immediately
- **FIN:** Finish, no more data from sender

---

## Deliverable 2: Port Scanning Script

### Objective
Create an enhanced bash script to scan multiple hosts and ports using /dev/tcp.

### Target List (sweep.txt)
```
10.0.5.31
10.0.5.32
10.0.5.33
10.0.5.1
```

### Port List (common_ports.txt)
```
21
22
23
25
53
80
110
143
443
445
3306
3389
8080
```

### Enhanced Port Scanner Script

```bash
#!/bin/bash

# Enhanced TCP Port Scanner
# Author: Dan (with team collaboration)
# Credits: Based on bash TCP scanning techniques
# Date: January 27, 2026
# Description: Scans multiple hosts for open TCP ports using /dev/tcp

# Color codes for output enhancement
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

# Function to display usage
usage() {
    echo "Usage: $0 -h <hosts_file> -p <ports_file> [-o <output_file>] [-t <timeout>]"
    echo "  -h: File containing list of target hosts (one per line)"
    echo "  -p: File containing list of ports to scan (one per line)"
    echo "  -o: Output file for results (default: scan_results.csv)"
    echo "  -t: Timeout in seconds (default: 2)"
    exit 1
}

# Function to check if file exists
check_file() {
    if [ ! -f "$1" ]; then
        echo -e "${RED}[ERROR]${NC} File not found: $1"
        exit 1
    fi
}

# Function to validate port number
validate_port() {
    if ! [[ "$1" =~ ^[0-9]+$ ]] || [ "$1" -lt 1 ] || [ "$1" -gt 65535 ]; then
        return 1
    fi
    return 0
}

# Default values
OUTPUT_FILE="scan_results.csv"
TIMEOUT=2

# Parse command line arguments
while getopts "h:p:o:t:" opt; do
    case $opt in
        h) HOSTS_FILE="$OPTARG";;
        p) PORTS_FILE="$OPTARG";;
        o) OUTPUT_FILE="$OPTARG";;
        t) TIMEOUT="$OPTARG";;
        *) usage;;
    esac
done

# Check required parameters
if [ -z "$HOSTS_FILE" ] || [ -z "$PORTS_FILE" ]; then
    echo -e "${RED}[ERROR]${NC} Missing required parameters"
    usage
fi

# Verify input files exist
check_file "$HOSTS_FILE"
check_file "$PORTS_FILE"

# Validate timeout
if ! [[ "$TIMEOUT" =~ ^[0-9]+$ ]]; then
    echo -e "${RED}[ERROR]${NC} Invalid timeout value: $TIMEOUT"
    exit 1
fi

# Initialize output file
echo "Host,Port,Status,Timestamp" > "$OUTPUT_FILE"

# Banner
echo "================================================"
echo "  Enhanced TCP Port Scanner"
echo "  Scanning hosts from: $HOSTS_FILE"
echo "  Scanning ports from: $PORTS_FILE"
echo "  Timeout: ${TIMEOUT}s"
echo "  Output: $OUTPUT_FILE"
echo "================================================"
echo ""

# Statistics
total_hosts=$(wc -l < "$HOSTS_FILE")
total_ports=$(wc -l < "$PORTS_FILE")
total_scans=$((total_hosts * total_ports))
current_scan=0
open_ports=0

echo -e "${YELLOW}[INFO]${NC} Total hosts: $total_hosts"
echo -e "${YELLOW}[INFO]${NC} Total ports: $total_ports"
echo -e "${YELLOW}[INFO]${NC} Total scans to perform: $total_scans"
echo ""

# Main scanning loop
while IFS= read -r host; do
    # Skip empty lines and comments
    [[ -z "$host" || "$host" =~ ^# ]] && continue
    
    echo -e "${YELLOW}[SCANNING]${NC} Target: $host"
    
    while IFS= read -r port; do
        # Skip empty lines and comments
        [[ -z "$port" || "$port" =~ ^# ]] && continue
        
        # Validate port
        if ! validate_port "$port"; then
            echo -e "${RED}[ERROR]${NC} Invalid port: $port"
            continue
        fi
        
        current_scan=$((current_scan + 1))
        progress=$((current_scan * 100 / total_scans))
        
        # Attempt connection with timeout
        if timeout "$TIMEOUT" bash -c "echo > /dev/tcp/$host/$port" 2>/dev/null; then
            timestamp=$(date '+%Y-%m-%d %H:%M:%S')
            echo "$host,$port,OPEN,$timestamp" >> "$OUTPUT_FILE"
            echo -e "  ${GREEN}[+]${NC} Port $port is ${GREEN}OPEN${NC} (Progress: $progress%)"
            open_ports=$((open_ports + 1))
        else
            # Uncomment the line below to log closed/filtered ports
            # echo "$host,$port,CLOSED,$timestamp" >> "$OUTPUT_FILE"
            echo -ne "  [-] Port $port (Progress: $progress%)\r"
        fi
    done < "$PORTS_FILE"
    
    echo "" # New line after host scan
done < "$HOSTS_FILE"

# Summary
echo ""
echo "================================================"
echo "  Scan Complete!"
echo "================================================"
echo -e "${GREEN}[SUMMARY]${NC}"
echo "  Total scans performed: $current_scan"
echo "  Open ports found: $open_ports"
echo "  Results saved to: $OUTPUT_FILE"
echo ""

# Display results
if [ $open_ports -gt 0 ]; then
    echo -e "${GREEN}[RESULTS]${NC} Open ports:"
    echo "Host,Port,Status,Timestamp"
    grep "OPEN" "$OUTPUT_FILE" | tail -n +2
fi

exit 0
```

### Script Enhancements

1. **Error Checking:**
   - File existence validation
   - Port number validation (1-65535)
   - Timeout validation
   - Empty line and comment handling

2. **Parameter & Option Checking:**
   - Command-line argument parsing with `getopts`
   - Usage function for help
   - Required parameter verification

3. **Output Enhancement:**
   - Color-coded output (errors in red, success in green, info in yellow)
   - Progress indicator showing percentage complete
   - CSV output format for easy data processing
   - Timestamp for each scan result
   - Summary statistics (total scans, open ports found)

4. **Features:**
   - Configurable timeout
   - Custom output file location
   - Real-time progress updates
   - Statistics tracking
   - Commented closed ports option

### Usage Examples

```bash
# Basic usage
./port_scanner.sh -h sweep.txt -p common_ports.txt

# With custom output and timeout
./port_scanner.sh -h sweep.txt -p common_ports.txt -o my_results.csv -t 3

# Display help
./port_scanner.sh
```

### Screenshot Placeholder
```
[INSERT SCREENSHOT HERE]
- Show script execution with colored output
- Display progress indicators
- Show final summary with open ports
- Include CSV output file content
```

### Sample Output
```
================================================
  Enhanced TCP Port Scanner
  Scanning hosts from: sweep.txt
  Scanning ports from: common_ports.txt
  Timeout: 2s
  Output: scan_results.csv
================================================

[INFO] Total hosts: 4
[INFO] Total ports: 13
[INFO] Total scans to perform: 52

[SCANNING] Target: 10.0.5.31
  [+] Port 22 is OPEN (Progress: 15%)
  [+] Port 80 is OPEN (Progress: 46%)
  [+] Port 443 is OPEN (Progress: 69%)
  [+] Port 3389 is OPEN (Progress: 92%)

...

================================================
  Scan Complete!
================================================
[SUMMARY]
  Total scans performed: 52
  Open ports found: 8
  Results saved to: scan_results.csv
```

---

## Deliverable 3: /dev/tcp Explanation

### Question
Can you find the `/dev/tcp/thehostip/thetcpport` file in Kali? What is going on?

### Investigation

When attempting to find this file:
```bash
ls -la /dev/tcp/
# Result: No such file or directory

find /dev -name "tcp"
# Result: Not found
```

### Explanation

**The `/dev/tcp/` "directory" does not actually exist as a physical file or directory on the filesystem.**

#### What is /dev/tcp/?

`/dev/tcp/` is a **special bash built-in feature**, not a real device file. Here's what's actually happening:

1. **Bash Built-in Feature:**
   - When bash encounters `/dev/tcp/host/port` or `/dev/udp/host/port`, it recognizes this as a special syntax
   - Bash itself creates the TCP/UDP connection internally
   - This feature is compiled into bash at build time (requires `--enable-net-redirections` flag)

2. **How It Works:**
   - When you redirect or read from `/dev/tcp/host/port`, bash:
     - Resolves the hostname to an IP address
     - Creates a socket
     - Initiates a TCP connection to the specified host:port
     - Returns a file descriptor that can be used for I/O operations

3. **Why It's Useful:**
   - Provides network functionality without external tools (nc, telnet, etc.)
   - Useful when you don't have other networking tools available
   - Helpful for penetration testing when tools are limited on the target
   - Lightweight alternative for simple network operations

4. **Example Usage:**
   ```bash
   # Test if port is open
   echo > /dev/tcp/10.0.5.31/80 && echo "Port 80 is open"
   
   # Read HTTP response
   exec 3<>/dev/tcp/www.example.com/80
   echo -e "GET / HTTP/1.0\r\n\r\n" >&3
   cat <&3
   
   # Close connection
   exec 3>&-
   ```

5. **Verification:**
   ```bash
   # Check if your bash supports /dev/tcp
   (echo >/dev/tcp/localhost/22) &>/dev/null && echo "Supported" || echo "Not supported"
   ```

#### Why You Can't Find It

- It's not in `/dev/` because it's not a device node
- It's not in the filesystem at all
- It's a virtual construct handled entirely by the bash shell
- The kernel never sees `/dev/tcp/` - bash intercepts and handles it

#### Related Features

- `/dev/tcp/host/port` - TCP connections
- `/dev/udp/host/port` - UDP connections
- Both IPv4 and IPv6 are supported (depending on bash compilation)

### Sources
- GNU Bash Manual: Redirections section
- `/dev/tcp` is part of bash's network redirections feature
- Not available in all shells (sh, dash, zsh don't support it by default)

---

## Deliverable 4: Nmap Default Scan

### Objective
Perform a default nmap scan and observe the scanning behavior.

### Command
```bash
sudo nmap 10.0.5.31
```

### Wireshark Observation
The default nmap scan begins with:
1. **ICMP echo request** (ping to check if host is up)
2. **SYN to port 80** (common HTTP port)
3. **SYN to port 443** (common HTTPS port)
4. **ICMP timestamp request** (additional host discovery)
5. **SYN scan to 1000 popular ports** (actual port scan)

### Expected Nmap Output Format
```
Starting Nmap 7.94 ( https://nmap.org ) at 2026-01-27 [TIME] EST
Nmap scan report for 10.0.5.31
Host is up (0.0010s latency).
Not shown: 996 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
443/tcp  open  https
3389/tcp open  ms-wbt-server

Nmap done: 1 IP address (1 host up) scanned in [X.XX] seconds
```

### Screenshot Placeholder
```
[INSERT SCREENSHOT HERE]
- Show nmap terminal output with open ports
- Display scan timing and host status
```

### Analysis
Default nmap scan behavior:
- Scans 1000 most common ports (not all 65535)
- Uses SYN scan (half-open scan) when run with sudo
- Performs host discovery before port scanning
- Identifies service names based on port numbers
- Shows response time and scan duration

---

## Deliverable 5: Open Port Analysis

### Objective
Find an open port (different from example) and observe the TCP flags in the SYN scan.

### Selected Port
**Port 3389 (RDP - Remote Desktop Protocol)**

### Wireshark Configuration
- **Display Filter:** `tcp.port == 3389 && ip.addr == 10.0.5.31`

### Expected Packet Sequence

For an **OPEN** port:
1. **Client → Server:** SYN packet
   - Flags: `SYN` set
   - Sequence number: Random initial value
   
2. **Server → Client:** SYN/ACK packet
   - Flags: `SYN + ACK` set
   - Acknowledges client's SYN
   - Provides server's sequence number
   
3. **Client → Server:** RST packet
   - Flags: `RST` set
   - Nmap terminates connection immediately (SYN scan technique)
   - This is why it's called a "half-open" scan

### Screenshot Placeholder
```
[INSERT SCREENSHOT HERE]
- Show Wireshark capture filtered for port 3389
- Highlight the three packets: SYN, SYN/ACK, RST
- Show TCP flags in packet details
```

### TCP Flag Analysis

| Packet | Source | Destination | Flags | Meaning |
|--------|--------|-------------|-------|---------|
| 1 | Scanner | Target:3389 | SYN | Connection request |
| 2 | Target:3389 | Scanner | SYN/ACK | Port is open, accepting connection |
| 3 | Scanner | Target:3389 | RST | Abort connection |

### Why SYN Scan?
- **Stealthy:** Doesn't complete the TCP handshake
- **Fast:** No need to establish full connections
- **Efficient:** Determines port state with minimal packets
- **Less logging:** Many systems only log completed connections

### Comparison: OPEN vs CLOSED vs FILTERED

| State | Response | Flags |
|-------|----------|-------|
| OPEN | SYN/ACK received | SYN, SYN/ACK, RST |
| CLOSED | RST/ACK received | SYN, RST/ACK |
| FILTERED | No response or ICMP unreachable | SYN, (timeout or ICMP) |

---

## Deliverable 6: Nmap with and without sudo

### Objective
Describe the difference between running nmap with and without sudo privileges.

### Commands
```bash
# With sudo (privileged)
sudo nmap 10.0.5.31 -p 3389

# Without sudo (unprivileged)
nmap 10.0.5.31 -p 3389
```

### Wireshark Analysis

#### With sudo (SYN Scan)
**Packet Sequence:**
1. Host Discovery:
   - ICMP Echo Request
   - SYN to port 443
   - SYN to port 80
   - ICMP Timestamp Request

2. Port Scan:
   - SYN → (to port 3389)
   - ← SYN/ACK (if open)
   - RST → (nmap closes connection)

**Total Packets:** 7 packets (4 for host discovery + 3 for port scan)

#### Without sudo (TCP Connect Scan)
**Packet Sequence:**
1. Host Discovery:
   - ICMP Echo Request (if permitted, otherwise skipped)
   - May fall back to other discovery methods

2. Port Scan:
   - SYN → (to port 3389)
   - ← SYN/ACK (if open)
   - ACK → (complete handshake)
   - PSH/ACK → (send data if needed)
   - FIN/ACK → (close connection)
   - ← FIN/ACK
   - ACK →

**Total Packets:** Many more packets due to full TCP connection

### Key Differences

| Aspect | With sudo (SYN Scan) | Without sudo (Connect Scan) |
|--------|----------------------|------------------------------|
| **Scan Type** | SYN scan (half-open) | TCP Connect scan (full connection) |
| **TCP Handshake** | Incomplete (SYN, SYN/ACK, RST) | Complete (SYN, SYN/ACK, ACK) |
| **Privileges** | Requires root/sudo | No special privileges |
| **Raw Sockets** | Uses raw sockets | Uses system connect() call |
| **Stealth** | More stealthy | Easier to detect |
| **Speed** | Faster (fewer packets) | Slower (full connection) |
| **Logging** | Less likely logged | Often logged by target |
| **Packets per Port** | ~3 packets | ~7+ packets |
| **Connection State** | Never fully established | Fully established then closed |
| **Reliability** | May have issues with firewalls | More reliable detection |

### Technical Explanation

#### SYN Scan (sudo required)
- Nmap crafts raw packets at the IP layer
- Requires CAP_NET_RAW capability (root/sudo)
- Sends SYN, waits for SYN/ACK, then sends RST
- Never completes the three-way handshake
- More efficient and harder to detect

#### Connect Scan (no sudo)
- Uses system's `connect()` system call
- Available to any user
- Establishes full TCP connection
- OS handles the complete handshake
- Connection is properly closed with FIN
- Creates entries in system logs

### Screenshot Placeholder
```
[INSERT TWO WIRESHARK SCREENSHOTS HERE]

Screenshot 1: With sudo
- Show 7 packets total
- Highlight: ICMP Echo, SYN to 443, SYN to 80, ICMP Timestamp
- Highlight: SYN, SYN/ACK, RST for port 3389

Screenshot 2: Without sudo
- Show more packets
- Highlight complete TCP handshake
- Show FIN sequence for connection closure
```

### Security Implications
- **For Attackers:** SYN scan is preferred (stealthy, fast)
- **For Defenders:** Monitor for both scan types
  - SYN scan: Look for incomplete handshakes, RST patterns
  - Connect scan: Will appear in connection logs
- **IDS/IPS:** Can detect both but SYN scans are harder to catch

---

## Deliverable 7: Nmap with -Pn Flag

### Objective
Use the `-Pn` flag to skip host discovery and observe the simplified scan.

### Command
```bash
sudo nmap 10.0.5.31 -p 3389 -Pn
```

### What -Pn Does
The `-Pn` flag (Skip Ping) tells nmap to:
- **Skip** all host discovery probes
- **Assume** the host is up
- **Proceed** directly to port scanning
- **Treat** all hosts as online

### Wireshark Analysis

**Expected Packets: Exactly 3**

1. **Packet 1:** SYN →
   - Source: Scanner
   - Destination: 10.0.5.31:3389
   - Flags: SYN
   - Purpose: Initiate connection to test port

2. **Packet 2:** ← SYN/ACK
   - Source: 10.0.5.31:3389
   - Destination: Scanner
   - Flags: SYN + ACK
   - Purpose: Port is open and responding

3. **Packet 3:** RST →
   - Source: Scanner
   - Destination: 10.0.5.31:3389
   - Flags: RST
   - Purpose: Terminate connection immediately

### Screenshot Placeholder
```
[INSERT SCREENSHOT HERE]
- Show Wireshark with exactly 3 packets
- Clearly show SYN, SYN/ACK, RST sequence
- Display TCP flags in detail
- No ICMP packets visible
```

### Comparison Table

| Scan Type | Command | Host Discovery | Port Scan Packets | Total Packets |
|-----------|---------|----------------|-------------------|---------------|
| **Default** | `sudo nmap 10.0.5.31 -p 3389` | Yes (ICMP, SYN to 80/443) | 3 (SYN, SYN/ACK, RST) | 7+ |
| **With -Pn** | `sudo nmap 10.0.5.31 -p 3389 -Pn` | No (skipped) | 3 (SYN, SYN/ACK, RST) | 3 |

### When to Use -Pn

**Use -Pn when:**
1. **Firewalls block ICMP:** Host is up but doesn't respond to ping
2. **Known live hosts:** Already confirmed host is active
3. **Stealth concerns:** Want to minimize discovery packets
4. **Time constraints:** Skip discovery to scan faster
5. **Specific ports only:** Only interested in certain services

**Don't use -Pn when:**
1. **Large network scans:** Will waste time scanning down hosts
2. **Unknown networks:** Host discovery helps identify live targets
3. **Network mapping:** Want to identify all active hosts

### Example Output
```bash
Starting Nmap 7.94 ( https://nmap.org ) at 2026-01-27 [TIME] EST
Nmap scan report for 10.0.5.31
Host is up (0.00040s latency).

PORT     STATE SERVICE
3389/tcp open  ms-wbt-server

Nmap done: 1 IP address (1 host up) scanned in 0.15 seconds
```

### Technical Details

**Why exactly 3 packets?**
- No ICMP echo request (skipped by -Pn)
- No SYN to port 80 (skipped by -Pn)
- No SYN to port 443 (skipped by -Pn)
- No ICMP timestamp (skipped by -Pn)
- Only the SYN scan packets remain (3 packets for open port)

**Advantages:**
- Minimal network footprint
- Faster scanning
- Bypasses ping blocking
- Simple and direct

**Disadvantages:**
- May scan hosts that are down
- No initial host state confirmation
- Could waste time on dead hosts in large scans

---

## Deliverable 8: Source Code Links

### GitHub Repository
All source code for this assignment has been uploaded to GitHub:

**Repository:** `https://github.com/[YourUsername]/penetration-testing-labs`

### Direct Links to Source Files

#### 1. Enhanced Port Scanner Script
- **File:** `port_scanner.sh`
- **Location:** `/scripts/port-scanning/`
- **Full URL:** `https://github.com/[YourUsername]/penetration-testing-labs/blob/main/scripts/port-scanning/port_scanner.sh`
- **Description:** Enhanced bash TCP port scanner with error checking, progress indicators, and CSV output

#### 2. Supporting Files
- **Hosts File:** `sweep.txt`
  - **URL:** `https://github.com/[YourUsername]/penetration-testing-labs/blob/main/scripts/port-scanning/sweep.txt`
  
- **Ports File:** `common_ports.txt`
  - **URL:** `https://github.com/[YourUsername]/penetration-testing-labs/blob/main/scripts/port-scanning/common_ports.txt`

#### 3. Technical Journal
- **Journal Entry:** `Assignment-2-1-Port-Scanning.md`
- **Location:** `/docs/assignments/`
- **Full URL:** `https://github.com/[YourUsername]/penetration-testing-labs/wiki/Assignment-2.1-Port-Scanning`
- **Description:** Detailed documentation of the assignment with findings and analysis

### Repository Structure
```
penetration-testing-labs/
├── scripts/
│   └── port-scanning/
│       ├── port_scanner.sh          # Main scanner script
│       ├── sweep.txt                # Target hosts
│       ├── common_ports.txt         # Port list
│       └── README.md                # Script documentation
├── docs/
│   ├── assignments/
│   │   └── Assignment-2-1-Port-Scanning.md
│   └── screenshots/
│       └── assignment-2-1/          # All screenshots
└── README.md
```

### Collaboration Credits
- **Team Members:** [List team member names if applicable]
- **Contributions:**
  - Error checking implementation
  - Progress indicator design
  - Output formatting
  - Testing and debugging

### Additional Resources
- **Wiki:** `https://github.com/[YourUsername]/penetration-testing-labs/wiki`
- **Issues/Improvements:** `https://github.com/[YourUsername]/penetration-testing-labs/issues`

---

## Summary and Reflection

### Key Learnings

1. **TCP Connection Basics:**
   - Observed the three-way handshake in practice
   - Understood TCP flag meanings (SYN, ACK, FIN, RST)
   - Learned connection teardown process

2. **Bash Networking:**
   - `/dev/tcp/` is a bash built-in, not a real file
   - Can perform network operations without external tools
   - Useful for scenarios with limited toolsets

3. **Nmap Scanning Techniques:**
   - Default scan includes host discovery
   - SYN scan vs Connect scan differences
   - Privilege levels affect scan methods
   - `-Pn` flag minimizes network footprint

4. **Script Development:**
   - Importance of error checking
   - User-friendly output enhances usability
   - Progress indicators improve user experience
   - CSV output enables further data analysis

### Practical Applications

1. **Penetration Testing:**
   - Multiple scanning methods for different scenarios
   - Stealth considerations in real engagements
   - Understanding what defenders see in logs

2. **Network Administration:**
   - Port scanning for network inventory
   - Identifying unauthorized services
   - Monitoring network changes

3. **Security Operations:**
   - Detecting scanning activity
   - Understanding attacker methodologies
   - Implementing appropriate defensive measures

### Tools and Techniques Mastered

- **Wireshark:** Packet capture and analysis
- **Nmap:** Port scanning and host discovery
- **Bash scripting:** Network operations and automation
- **TCP/IP:** Protocol understanding and behavior
- **Network security:** Scanning detection and prevention

---

## Appendix

### Common Nmap Commands Reference

```bash
# Basic scans
sudo nmap [target]                    # Default scan (1000 common ports)
sudo nmap -p- [target]                # All 65535 ports
sudo nmap -p 80,443 [target]          # Specific ports
sudo nmap -p 1-1000 [target]          # Port range

# Scan types
sudo nmap -sS [target]                # SYN scan (default with sudo)
sudo nmap -sT [target]                # TCP Connect scan
sudo nmap -sU [target]                # UDP scan
sudo nmap -sA [target]                # ACK scan (firewall detection)

# Host discovery
sudo nmap -sn [target]                # Ping scan (no port scan)
sudo nmap -Pn [target]                # Skip ping (assume host up)
sudo nmap -PS80,443 [target]          # TCP SYN ping on ports
sudo nmap -PA80,443 [target]          # TCP ACK ping on ports

# Timing and performance
sudo nmap -T0 [target]                # Paranoid (slowest)
sudo nmap -T1 [target]                # Sneaky
sudo nmap -T2 [target]                # Polite
sudo nmap -T3 [target]                # Normal (default)
sudo nmap -T4 [target]                # Aggressive
sudo nmap -T5 [target]                # Insane (fastest)

# Output formats
sudo nmap -oN scan.txt [target]       # Normal output
sudo nmap -oX scan.xml [target]       # XML output
sudo nmap -oG scan.gnmap [target]     # Greppable output
sudo nmap -oA scan [target]           # All formats

# Service detection
sudo nmap -sV [target]                # Version detection
sudo nmap -O [target]                 # OS detection
sudo nmap -A [target]                 # Aggressive (OS, version, scripts, traceroute)
```

### Wireshark Display Filters

```
# Filter by IP
ip.addr == 10.0.5.31
ip.src == 10.0.5.31
ip.dst == 10.0.5.31

# Filter by port
tcp.port == 80
tcp.srcport == 80
tcp.dstport == 80

# Filter by TCP flags
tcp.flags.syn == 1                    # SYN packets
tcp.flags.ack == 1                    # ACK packets
tcp.flags.syn == 1 && tcp.flags.ack == 1   # SYN/ACK packets
tcp.flags.rst == 1                    # RST packets
tcp.flags.fin == 1                    # FIN packets

# Combination filters
tcp.port == 80 && ip.addr == 10.0.5.31
tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.port == 3389
```

### Common Port Reference

| Port | Protocol | Service |
|------|----------|---------|
| 21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 8080 | TCP | HTTP-Alt |

---
