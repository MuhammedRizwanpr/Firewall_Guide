# Firewall Guide

*A concise, practical guide describing what a firewall is, how it works, how to enable and manage it on Ubuntu, important commands (UFW + iptables), and example screenshots for before/after rule changes.*

---

## 1. What is a Firewall?

A **firewall** is a network security component that controls traffic between networks or between a host and the network. It filters packets (or connections) using rules to **allow**, **deny**, or **drop** traffic based on criteria like IP address, port, protocol, and connection state.

Firewalls protect systems by limiting which network services are reachable from other machines and by restricting which outbound connections are allowed.

---

## 2. How a Firewall Works (simple)

- **Packet filtering**: Inspects packet headers (source/destination IP, port, protocol) and decides whether to forward or drop them.
- **Stateful inspection / connection tracking**: Tracks connection states (`NEW`, `ESTABLISHED`, `RELATED`) so replies to allowed outgoing connections are permitted while unsolicited new incoming connections can be blocked.
- **Application-level filtering** (more advanced): Inspects data payloads to enforce rules for specific protocols.

On Linux, firewalls are typically managed by **iptables/nftables** (the kernel-level packet filter) and by friendlier front-ends like **UFW** (Uncomplicated Firewall).

---

## 3. Common Firewall Components on Ubuntu

- **UFW (Uncomplicated Firewall)**: Simple command-line front-end for managing firewall rules. (Recommended for most users.)
- **iptables / nftables**: Low-level, powerful tools for packet filtering. iptables is widespread; nftables is the modern replacement.
- **conntrack**: Kernel connection-tracking subsystem used by stateful firewalls.

---

## 4. Enabling and Managing UFW (recommended)

### Check status

```bash
sudo ufw status verbose
```

### Set reasonable defaults

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

### Allow common services

```bash
sudo ufw allow OpenSSH     # or: sudo ufw allow 22
sudo ufw allow 80/tcp      # HTTP
sudo ufw allow 443/tcp     # HTTPS
```

### Enable UFW

```bash
sudo ufw enable
```

### Disable or reset

```bash
sudo ufw disable
sudo ufw reset
```

### Remove a rule by number

```bash
sudo ufw status numbered
sudo ufw delete <number>
```

### Logging

```bash
sudo ufw logging on
sudo ufw logging low    # low/medium/high/full
```

---

## 5. What is a Rule? (simple explanation)

A **rule** is an instruction the firewall uses to decide what to do with a packet or connection. Examples:

- `allow from 10.0.0.5 to any port 22` — permit SSH from a single IP
- `deny from 0.0.0.0/0 to any port 23` — block Telnet for everyone

Rules may match by source/destination IP, ports, protocol (tcp/udp), interface, or connection state.

---

## 6. Important iptables (and nftables) Commands (reference)

> **Note:** UFW alters iptables rules under the hood. Use iptables only if you need low-level control.

### List current iptables rules

```bash
sudo iptables -L -n -v
```

### Flush (clear) rules (be careful)

```bash
sudo iptables -F
sudo iptables -X
```

### Set policy defaults

```bash
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD DROP
```

### Allow established/related traffic (important for stateful behavior)

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

### Allow SSH (example)

```bash
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
```

### Allow HTTP/HTTPS

```bash
sudo iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
```

### Drop everything else (after adding allowed rules)

```bash
sudo iptables -A INPUT -j DROP
```

### Save/restore rules (Debian/Ubuntu)

```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save
# or use: sudo iptables-save > /etc/iptables/rules.v4
```

---

## 7. Most Useful UFW Commands (quick cheat-sheet)

```bash
sudo ufw status verbose
sudo ufw enable
sudo ufw disable
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw deny 23
sudo ufw delete allow 80/tcp
sudo ufw status numbered
sudo ufw logging on
sudo ufw reset
```

---

## 8. Testing with Nmap (before / after rules)

To verify how your host appears from an attacker or scanner (Kali), use `nmap` from the scanner.

## BEFORE
![before](screenshot/image1.png)

## AFTER

![after](screenshot/image2.png)

### Expected results

- **Before adding allow rules** (and with default `deny incoming`): ports you did not explicitly allow will likely show as **filtered**.
- **After allowing 22, 80, 443**: those ports should show as **open** if services are listening, or **closed** if firewall allows but no service is running.

---

##

---

## 10. Quick Troubleshooting Tips

- If `nmap` shows everything filtered/ignored but you expect open ports, check:

  - VM network mode (NAT vs Bridged/Host-only)
  - Whether the service is actually running (`sudo ss -tlnp | grep :80`)
  - UFW status: `sudo ufw status verbose`
  - Are you scanning the correct IP?

- If you need to watch packets arriving: use `sudo tcpdump -i any tcp and port 80 -A` to observe payloads.

---

## 11. Recommended Reading / Next steps

- `man ufw`, `man iptables`, `man nft`.
- Practice: set defaults to deny incoming, allow SSH, enable UFW, then test from Kali with `nmap -sS` and `nmap -Pn`.

---

*End of guide.*

