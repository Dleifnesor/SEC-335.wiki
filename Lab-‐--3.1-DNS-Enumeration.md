# Class Activity 3.1 — DNS Enumeration

**Course:** SEC-335 Ethical Hacking & Penetration Testing  
**Points:** 9 (1 point per deliverable)

---

## DNS Enumeration Using Bash

>  DNS can be a treasure trove of information for penetration testers. Hostnames, naming conventions, hierarchical namespaces and of course IP resolution can focus your attack efforts. A misconfigured DNS server can also provide a great deal of information.

In lab 2.1 we used a technique to port scan using bash. With a partner, revise your code to repeat this scan against `10.0.5.0/24`, targeting the TCP port associated with DNS. Pass a network prefix like `10.0.5` and a port `53` and scan from `.1` through `.254` on the network for DNS.

### Deliverable 1 — Bash DNS Port Scan

Provide a screenshot of your `/24` port scan against `10.0.5.0/24`.

**Script: `dns-port-scan.sh`**

```bash
#!/bin/bash
# dns-port-scan.sh
# Scans a /24 network for a specific open TCP port using /dev/tcp
# Usage: ./dns-port-scan.sh <network_prefix> <port>
# Example: ./dns-port-scan.sh 10.0.5 53

network=$1
port=$2

if [ -z "$network" ] || [ -z "$port" ]; then
    echo "Usage: ./dns-port-scan.sh <network_prefix> <port>"
    echo "Example: ./dns-port-scan.sh 10.0.5 53"
    exit 1
fi

for host in $(seq 1 254); do
    timeout 1 bash -c "echo >/dev/tcp/$network.$host/$port" 2>/dev/null &&
        echo "$network.$host is open on port $port"
done
```

**Run:**

```bash
chmod +x dns-port-scan.sh
./dns-port-scan.sh 10.0.5 53
```

---

## Organizing Source Code

### Deliverable 2 — GitHub Source for /24 Port Scanner

Provide a screenshot showing your directory structure and the source code of your `/24` port scanner on GitHub.

**Git workflow:**

```bash
# Clone your repo on Kali (if not already done)
git clone https://github.com/<your-username>/sec-335.git
cd sec-335

# Create organized directory structure
mkdir -p scripts/week3

# Copy your script into the repo
cp dns-port-scan.sh scripts/week3/

# Stage, commit, and push
git add scripts/week3/dns-port-scan.sh
git commit -m "Add DNS port scanner for Activity 3.1"
git push origin main
```

---

## DNS Reverse Lookup

Ignore `10.0.5.2` (the firewall) and focus on the DNS server at `10.0.5.22`.

**Attempt a zone transfer (this will fail — secured DNS server):**

```bash
nslookup
> server 10.0.5.22
> set type=any
> ls -d sec335.local
```

**Reverse lookup with nslookup (using a specific DNS server):**

```bash
nslookup <target_ip> <dns_server>
# Example:
nslookup 10.0.5.22 10.0.5.22
```

### Deliverable 3 — DNS Resolving Script

Write a script that takes a network prefix and a specific DNS server to perform a reverse lookup. Assume a `/24` network.

**Script: `dns-resolver.sh`**

```bash
#!/bin/bash
# dns-resolver.sh
# Performs reverse DNS lookups across a /24 network using a specified DNS server
# Usage: ./dns-resolver.sh <network_prefix> <dns_server>
# Example: ./dns-resolver.sh 10.0.5 10.0.5.22

network=$1
dns_server=$2

if [ -z "$network" ] || [ -z "$dns_server" ]; then
    echo "Usage: ./dns-resolver.sh <network_prefix> <dns_server>"
    echo "Example: ./dns-resolver.sh 10.0.5 10.0.5.22"
    exit 1
fi

for host in $(seq 1 254); do
    result=$(nslookup "$network.$host" "$dns_server" 2>/dev/null | grep "name =" | awk '{print $NF}')
    if [ -n "$result" ]; then
        echo "$network.$host  -  $result"
    fi
done
```

**Run:**

```bash
chmod +x dns-resolver.sh
./dns-resolver.sh 10.0.5 10.0.5.22
```

### Deliverable 4 — GitHub Source for dns-resolver.sh

Provide a screenshot showing your directory structure and the source code of your DNS resolver on GitHub.

```bash
cp dns-resolver.sh scripts/week3/
git add scripts/week3/dns-resolver.sh
git commit -m "Add DNS resolver script for Activity 3.1"
git push origin main
```

---

## Using NMAP

### Deliverable 5 — nmap Hunt for DNS Servers

Use nmap to find your DNS servers with the following requirements:

- Skip host discovery
- Use grepable output to send results to `dns-servers2.txt`
- Only scan for a single TCP port across `10.0.5.0/24`
- Only report "open" ports
- Use a bash one-liner to list unique IP addresses that respond to DNS lookups

**nmap scan:**

```bash
sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24
```

| Flag | Purpose |
|------|---------|
| `-Pn` | Skip host discovery |
| `-p 53` | Scan only TCP port 53 (DNS) |
| `--open` | Only report open ports |
| `-oG dns-servers2.txt` | Grepable output to file |

**Parse unique IPs from grepable output:**

```bash
grep "53/open" dns-servers2.txt | awk '{print $2}' | sort -u
```

---

## Reverse Lookup with NMAP

### Deliverable 6 — Reverse Lookup with nmap

Use nmap `-sL` (list targets) while specifying a DNS server, then parse the output with `grep` and `cut`/`awk`.

**nmap reverse lookup command:**

```bash
sudo nmap -sL --dns-server 10.0.5.22 10.0.5.0/24 | grep "(" | awk '{print $5, $6}'
```

**Alternative parsing:**

```bash
sudo nmap -sL --dns-server 10.0.5.22 10.0.5.0/24 | grep -v "not scanned" | grep "(" | awk '{print $5, $6}' | tr -d '()'
```

This will produce a list of hostnames and their associated IP addresses from the DNS server's records.

---

## Zone Transfer

Reference: [https://digi.ninja/projects/zonetransferme.php](https://digi.ninja/projects/zonetransferme.php)

This security researcher has set up a weak DNS server that allows zone transfers. Use the following commands to see what a successful zone transfer looks like.

**Step 1 — Find the name servers:**

```bash
nslookup -type=ns zonetransfer.me
```

>  Note: In some later versions of Kali, you may need to hunt down the name servers within very verbose output.

**Step 2 — Attempt the zone transfer:**

```bash
dig axfr zonetransfer.me @nsztm1.digi.ninja > zt.txt
```

**Step 3 — Parse zt.txt:**

```bash
cat zt.txt
```

### Deliverable 7 — Zone Transfer Parsing

Parse `zt.txt` to extract hostnames and associated IP addresses.

```bash
grep -E "IN\s+A\s+" zt.txt | awk '{print $1, $NF}'
```

**Alternative approach:**

```bash
cat zt.txt | grep "IN" | grep -v "SOA\|NS\|MX\|TXT\|HINFO\|SRV\|AAAA\|RRSIG\|NSEC\|DNSKEY" | awk '{print $1, $NF}'
```

---

## Commands Reference

| Command | Description |
|---------|-------------|
| `./dns-port-scan.sh 10.0.5 53` | Bash TCP port scan for DNS across /24 |
| `./dns-resolver.sh 10.0.5 10.0.5.22` | Reverse DNS lookup across /24 using specific server |
| `nslookup <ip> <dns_server>` | Manual reverse lookup |
| `sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24` | nmap scan for DNS servers |
| `grep "53/open" dns-servers2.txt \| awk '{print $2}' \| sort -u` | Parse unique DNS server IPs |
| `sudo nmap -sL --dns-server 10.0.5.22 10.0.5.0/24` | nmap reverse lookup |
| `nslookup -type=ns zonetransfer.me` | Find name servers |
| `dig axfr zonetransfer.me @nsztm1.digi.ninja > zt.txt` | Zone transfer |
| `grep -E "IN\s+A\s+" zt.txt \| awk '{print $1, $NF}'` | Parse zone transfer results |
