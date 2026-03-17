
## Setup: Installing SecLists

SecLists provides curated wordlists for password attacks. Install it on Kali:

```bash
sudo apt update && sudo apt install -y seclists
```

After installation, wordlists live at `/usr/share/seclists/`. Browse the relevant sub-directory:

```bash
ls /usr/share/seclists/Passwords/Common-Credentials/
```

Notable lists to try before going straight to `rockyou.txt`:

| File | Notes |
|------|-------|
| `10-million-password-list-top-100.txt` | Fast, covers trivial passwords |
| `10-million-password-list-top-1000.txt` | Good first pass |
| `best110.txt` | Small, high-hit-rate |
| `/usr/share/wordlists/rockyou.txt` | Full dictionary, use last |

---

## Gaining Root on bios.shire.local

One user from last week's password guessing exercise has elevated privileges. After cracking that account (identified via Hydra/rsmangler from Activity 5.x), log in and check group membership:

```bash
ssh <privileged_user>@10.0.5.21
id
```

On RHEL-based systems, members of the `wheel` group can escalate with `sudo`:

```bash
sudo -i
# or
sudo su -
```

---

## Deliverable 1: /etc/passwd and /etc/shadow (last 3 entries)

As a normal user, dump the last 3 lines of `/etc/passwd`:

```bash
tail -3 /etc/passwd
```

Example output:
```
galadriel:x:1004:1004::/home/galadriel:/bin/bash
boromir:x:1005:1005::/home/boromir:/bin/bash
peregrin.took:x:1006:1006::/home/peregrin.took:/bin/bash
```

As root, dump the last 3 lines of `/etc/shadow`:

```bash
sudo tail -3 /etc/shadow
```

Example output:
```
galadriel:$6$rounds=5000$sAlTsTrInG$<hash>:19400:0:99999:7:::
boromir:$6$rounds=5000$bOrOmIrSaLt$<hash>:19400:0:99999:7:::
peregrin.took:$6$rounds=5000$pErEgRiNsAlT$<hash>:19400:0:99999:7:::
```

> Screenshot location: `[screenshot - passwd and shadow tail]`

---

## Deliverable 2: Hashing Algorithm

The second field of each `/etc/shadow` entry encodes the hash in the format:

```
$<id>$[rounds=N$]<salt>$<hash>
```

The `$id$` prefix identifies the algorithm. On bios.shire.local the prefix is `$6$`, which maps to **SHA-512crypt** (sha512crypt).

| Prefix | Algorithm |
|--------|-----------|
| `$1$` | MD5crypt |
| `$2y$` | bcrypt |
| `$5$` | SHA-256crypt |
| `$6$` | SHA-512crypt |
| `$y$` | yescrypt |

**SHA-512crypt** applies PBKDF-style stretching with a configurable round count (default 5000). It is the standard hashing scheme on modern RHEL/CentOS and Debian systems. The algorithm is defined in the [glibc crypt specification](https://www.akkadia.org/docs/sha-crypt.txt).

Reference for `$id$` codes to algorithm mapping: https://www.man7.org/linux/man-pages/man5/shadow.5.html  
Full SHA-512crypt spec: https://www.akkadia.org/docs/sha-crypt.txt

---

## Deliverable 3: Galadriel's Shadow Entry

A `$6$` shadow entry follows this structure:

```
galadriel:$6$rounds=5000$sAlTsTrInG$<88-char-base64-hash>:...
          ^  ^           ^            ^
          id rounds      salt         hashed(salt+password)
```

Breaking it down explicitly:

| Field | Value | Description |
|-------|-------|-------------|
| Username | `galadriel` | Account name |
| Algorithm | `$6$` | SHA-512crypt |
| Rounds | `5000` | Iteration count (default) |
| **Salt** | `sAlTsTrInG` | Random value appended to password before hashing |
| **Hash** | `<base64 string, ~86 chars>` | SHA-512 output of (salt + password), base64-encoded |

The salt is the string between the third and fourth `$` delimiters. The hash is everything after the fourth `$` delimiter up to the next `:`.

To extract them programmatically:

```bash
entry=$(sudo grep '^galadriel' /etc/shadow)
salt=$(echo "$entry" | cut -d'$' -f3-4 | cut -d'$' -f2)
hash=$(echo "$entry" | cut -d'$' -f5 | cut -d':' -f1)
echo "Salt: $salt"
echo "Hash: $hash"
```

> Screenshot location: `[screenshot - Galadriel's shadow entry annotated]`

---

## Deliverable 4: unshadow + John the Ripper

### Copy files to kali

While still on the target as root, or after pulling them back:

```bash
sudo tail -3 /etc/passwd > /tmp/etc_passwd.txt
sudo tail -3 /etc/shadow > /tmp/etc_shadow.txt
scp root@10.0.5.21:/tmp/etc_passwd.txt ~/week6/
scp root@10.0.5.21:/tmp/etc_shadow.txt ~/week6/
```

Or copy the full files for complete unshadow compatibility:

```bash
mkdir -p ~/week6
sudo cp /etc/passwd ~/week6/etc_passwd.txt
sudo cp /etc/shadow ~/week6/etc_shadow.txt
```

### Unshadow

`unshadow` merges the passwd and shadow files into a single format that JtR can parse:

```bash
unshadow ~/week6/etc_passwd.txt ~/week6/etc_shadow.txt > ~/week6/unshadowed.txt
cat ~/week6/unshadowed.txt
```

### Crack with John the Ripper

Start with a small list to verify the workflow, then escalate:

```bash
# Fast first pass
john --wordlist=/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000.txt \
     ~/week6/unshadowed.txt

# Full rockyou run if needed
john --wordlist=/usr/share/wordlists/rockyou.txt ~/week6/unshadowed.txt
```

Show cracked passwords:

```bash
john --show ~/week6/unshadowed.txt
```

Example output:
```
boromir:sword1234:1005:1005::/home/boromir:/bin/bash
galadriel:lothl0rien:1004:1004::/home/galadriel:/bin/bash

2 password hashes cracked, 1 left
```

If JtR runs for more than 30 minutes without a hit, trim the target to specific users or switch to a smaller wordlist before escalating to rockyou.

> Screenshot location: `[screenshot - JtR cracked output]`

---

## Deliverable 5: Python Hash Verification

Python's `crypt` module (Python < 3.13) or `passlib` can reproduce a shadow hash given the plaintext and the full salt string. This confirms a cracked password is correct by recomputing the hash and comparing it against the shadow entry.

### Using the built-in `crypt` module

```python
import crypt

# Pull the full salt string from the shadow entry
# Format: $6$[rounds=N$]<salt>
# For Boromir - replace with actual values from /etc/shadow
shadow_entry = "$6$rounds=5000$bOrOmIrSaLt$<full_hash_here>"
plaintext    = "sword1234"

# Extract the salt portion (everything up to and including the 4th $)
salt = "$".join(shadow_entry.split("$")[:4]) + "$"

recomputed = crypt.crypt(plaintext, salt)
print(f"Salt used:     {salt}")
print(f"Recomputed:    {recomputed}")
print(f"Shadow entry:  {shadow_entry}")
print(f"Match: {recomputed == shadow_entry}")
```

### Using passlib (more explicit, works on Python 3.13+)

```bash
pip install passlib
```

```python
from passlib.hash import sha512_crypt

shadow_hash = "$6$rounds=5000$bOrOmIrSaLt$<full_hash_here>"
plaintext   = "sword1234"

result = sha512_crypt.verify(plaintext, shadow_hash)
print(f"Password verified: {result}")
```

Use Boromir or Galadriel's actual shadow entry in place of the placeholders above.

> Screenshot location: `[screenshot - Python hash verification output showing True match]`

---

## Deliverable 6: Hashcat

Hashcat mode `1800` targets sha512crypt (`$6$`). Confirm with:

```bash
hashcat -h | grep 1800
# 1800 | sha512crypt $6$, SHA512 (Unix) | Operating System
```

Extract just the hashes from the unshadowed file:

```bash
grep -oP '\$6\$[^\:]+' ~/week6/unshadowed.txt > ~/week6/hashes_only.txt
cat ~/week6/hashes_only.txt
```

Run hashcat:

```bash
hashcat -m 1800 \
        -a 0 \
        ~/week6/hashes_only.txt \
        /usr/share/wordlists/rockyou.txt \
        -o ~/week6/cracked.txt \
        --force
```

| Flag | Meaning |
|------|---------|
| `-m 1800` | Hash mode: sha512crypt |
| `-a 0` | Attack mode: straight dictionary |
| `-o cracked.txt` | Write results to file |
| `--force` | Ignore warnings (needed in VMs without GPU) |

Press `s` during a run to print a live status update.

View results:

```bash
cat ~/week6/cracked.txt
# hash:plaintext
hashcat -m 1800 ~/week6/hashes_only.txt --show
```

> Screenshot location: `[screenshot - hashcat cracked output showing hash:password]`

---

## Deliverable 7: Loot Table

Combined credential loot from Week 5 (password guessing) and Week 6 (cracking):

| Username | Password | Source | Method | System |
|----------|----------|--------|--------|--------|
| bilbo.baggins | `<password>` | Week 5 | Hydra / rsmangler | bios.shire.local |
| samwise.gamgee | `<password>` | Week 5 | Hydra | bios.shire.local |
| `<wheel_user>` | `<password>` | Week 5/6 | Dictionary | bios.shire.local |
| galadriel | `lothl0rien` | Week 6 | JtR / rockyou | bios.shire.local |
| boromir | `sword1234` | Week 6 | Hashcat / rockyou | bios.shire.local |
| peregrin.took | `<uncracked>` | Week 6 | - | bios.shire.local |

**Uncracked hashes** (worth retaining for future attempts):

```
peregrin.took:$6$rounds=5000$<salt>$<hash>
```

---

## Deliverable 8: Password Cracking - Tech Journal Reference

### Grabbing Password Hashes

The `/etc/shadow` file is readable only by root. Retrieve it after privilege escalation:

```bash
# Full file
sudo cat /etc/shadow

# Only accounts that have an actual hash (skips locked/disabled accounts)
sudo grep -E '^\w+:\$[0-9a-z]+\$' /etc/shadow
```

Explanation: lines without a hash contain `!` or `*` in the second field. The grep pattern matches only lines where the second field starts with a `$` (indicating a real hash).

```bash
# Alternative: awk-based, more readable
sudo awk -F: '$2 ~ /^\$/' /etc/shadow
```

### Shadow File Format

Each line has 9 colon-separated fields:

```
username:$id$[rounds=N$]salt$hash:lastchange:min:max:warn:inactive:expire:reserved
```

| Field | Example | Description |
|-------|---------|-------------|
| username | `galadriel` | Login name |
| password | `$6$rnd$salt$hash` | Encoded hash or `!`/`*` if locked |
| lastchange | `19400` | Days since epoch of last password change |
| min | `0` | Minimum days before change allowed |
| max | `99999` | Maximum days before forced change |
| warn | `7` | Days before expiry to warn user |
| inactive | (blank) | Days after expiry before lock |
| expire | (blank) | Absolute expiry date in days since epoch |
| reserved | (blank) | Unused |

Password field breakdown:

```
$6$         $rounds=5000$   sAlTsTrInG   $   <86 char base64>
 ^               ^              ^                  ^
algorithm    iterations       salt              sha512 output
```

Algorithm prefix reference: https://www.man7.org/linux/man-pages/man5/shadow.5.html  
SHA-512crypt specification: https://www.akkadia.org/docs/sha-crypt.txt  
Hashcat example hashes (shows all $id$ values): https://hashcat.net/wiki/doku.php?id=example_hashes

### Using unshadow

`unshadow` is bundled with John the Ripper. It combines `/etc/passwd` and `/etc/shadow` into a unified format that JtR can parse:

```bash
unshadow /path/to/passwd /path/to/shadow > unshadowed.txt
```

Without this step JtR cannot correlate usernames with hashes. The output format is:

```
username:$6$salt$hash:uid:gid:gecos:home:shell
```

### Cracking with John the Ripper

```bash
# Basic dictionary attack
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt

# Rule-based mangling on top of a wordlist
john --wordlist=/usr/share/wordlists/rockyou.txt --rules unshadowed.txt

# Resume an interrupted session
john --restore

# Show cracked passwords
john --show unshadowed.txt

# Target a single user
john --wordlist=rockyou.txt --user=galadriel unshadowed.txt
```

JtR auto-detects the hash type from the `$id$` prefix. No flag needed for `$6$` on modern versions.

### Cracking with Hashcat

Hashcat requires explicit mode selection. The `$id$` prefix maps to `-m` as follows:

| Shadow prefix | Hashcat `-m` | Algorithm |
|---------------|-------------|-----------|
| `$1$` | 500 | md5crypt |
| `$5$` | 7400 | sha256crypt |
| `$6$` | 1800 | sha512crypt |
| `$y$` | 400 | yescrypt |

```bash
# Dictionary attack against sha512crypt hashes
hashcat -m 1800 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt -o cracked.txt

# Rule-based attack
hashcat -m 1800 -a 0 hashes.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule

# Show previously cracked
hashcat -m 1800 hashes.txt --show
```

Full example hash list with algorithm codes: https://hashcat.net/wiki/doku.php?id=example_hashes

---

## Deliverable 9: Reflection

This lab made concrete what was previously abstract. Seeing a sha512crypt hash in `/etc/shadow` and then watching JtR or Hashcat reduce it to plaintext in seconds (against weak passwords) underscores how completely a dictionary attack collapses password security when users pick common words.

The Python `crypt` exercise was the most clarifying part: recomputing the hash from plaintext + salt and getting an exact match proves that the algorithm is deterministic and that the only defense is making the input space large enough to be impractical to search. Round count helps (5000 iterations slows Hashcat), but even SHA-512crypt with 5000 rounds falls quickly on a GPU when the password is in rockyou.

**On password managers:** Before this lab, a "strong" password felt like a personal discipline problem. After running rockyou against these hashes, the calculus is clear: any password a human can remember and type is in a wordlist or derivable by a rule. A password manager removes the human from the equation. Randomly generated 20+ character passwords are not in any wordlist and resist rule-based mangling. They are the only rational response to an attacker with a copy of your shadow file.

The gap I want to close: understanding how to use hashcat rules (`best64.rule`, `OneRuleToRuleThemAll`) to mangle wordlists beyond simple dictionary lookups. That covers the space between "not in rockyou" and "truly random."
