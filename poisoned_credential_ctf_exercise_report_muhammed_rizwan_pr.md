# POISONED CREDENTIAL — CTF EXERCISE REPORT

**Author:** Muhammed Rizwan PR\
**Date:** November 7, 2025\
**Challenge:** Poisoned Credential — Blue Team CTF\
**Challenge link:** [https://cyberdefenders.org/blueteam-ctf-challengespoisonedcredentials/](https://cyberdefenders.org/blueteam-ctf-challengespoisonedcredentials/)\
**Environment / Scope:** Lab CTF environment; network traffic captured and analysed with Wireshark.

---

## Executive summary

This exercise demonstrates a credential-poisoning attack that leverages LLMNR (Link-Local Multicast Name Resolution) and NetBIOS Name Service (NBT-NS). An attacker on the local network answered name-resolution requests with a forged response, causing a victim to resolve a hostname to the attacker’s IP. The victim then attempted authentication to the attacker-controlled host, exposing NTLM authentication data and resulting in a compromised user account.

**Severity / Impact:** High — the attacker obtained authentication data that allowed access to the victim account and could enable lateral movement.

**Quick recommendation:** Disable LLMNR and NetBIOS where possible, enforce MFA, and implement network access controls (802.1X / NAC) and monitoring for name-resolution anomalies.

---

## Timeline of key events

| Time (local) | Event                                                                                                    |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| T0           | Victim sends LLMNR/NBNS query for a mistyped hostname (`fileshaare`) because DNS did not resolve.        |
| T0 + short   | Attacker replies to the LLMNR/NBNS query claiming the requested name and supplying IP `192.168.232.215`. |
| T0 + short   | Victim connects to the attacker IP and initiates SMB authentication (NTLM challenge/response).           |
| T0 + short   | Attacker captures the NTLM authentication exchange and records account name `janesmith`.                 |
| T0 + short   | Analyst identifies malicious traffic in Wireshark and isolates attacker IP for further analysis.         |

> *Note:* times are relative to capture order; include absolute timestamps from pcap when available in production reports.

---

## Indicators of Compromise (IOCs)

- **Attacker IP:** `192.168.232.215`
- **Compromised account:** `janesmith`
- **Observed mistyped query:** `fileshaare` (LLMNR/NBNS)
- **Protocols observed:** LLMNR, NBNS, SMB2/NTLM

Store PCAPs and log extracts alongside this report. Label files clearly (see Appendix A).

---

## Evidence collected

1. **Packet capture (PCAP):** Full network capture containing LLMNR/NBNS responses, SMB/NTLM negotiation, and subsequent traffic.
2. **Screenshots:** Filtered Wireshark views showing the mistyped query, LLMNR/NBNS reply, attacker IP conversations, and SMB authentication revealing username.
3. **Log snippets:** Relevant SMB/Windows event logs (if exported) showing authentication attempts.

**Where artifacts are stored:** `./artifacts/poisoned_credential/` (pcap, screenshots, logs). Include a README in the folder describing each file.

---

## Analysis — how the compromise occurred (simple)

1. A Windows client failed to resolve a hostname via DNS and broadcast an LLMNR/NBNS query for `fileshaare`.
2. An attacker on the same local subnet replied to the query, claiming the requested hostname and returning their IP `192.168.232.215`.
3. The client trusted the name resolution and attempted to connect to the claimed host using SMB. SMB negotiation triggered an NTLM authentication exchange.
4. The attacker captured the NTLM challenge/response and obtained the username `janesmith` (and the hash). Using NTLM relay or offline cracking, the attacker could reuse or recover credentials to access resources.

**Technical layers involved:** Application layer (LLMNR/NBNS and SMB/NTLM) and Network layer (host IP routing). The exploitation vector is an application-layer name-resolution spoof leading to network-layer redirection.

---

## Steps taken during analysis

1. Opened the PCAP in Wireshark.
2. Applied filters to isolate name-resolution traffic: `llmnr || nbns`.
3. Identified a mistyped query `fileshaare` and observed an immediate reply from `192.168.232.215`.
4. Filtered traffic by attacker IP: `ip.addr == 192.168.232.215` to enumerate all hosts communicating with the attacker.
5. Inspected SMB/HTTP traffic to locate authentication exchanges and extracted the username `janesmith` from the NTLM negotiation.
6. Captured screenshots of each evidence step (see Appendix B for references).

---

## Containment & remediation (recommended)

**Immediate containment actions:**

- Isolate or block `192.168.232.215` at switch or firewall level.
- Disable or lock the compromised account `janesmith` and force a password reset.
- If credentials may have been reused elsewhere, rotate those credentials and revoke any associated sessions/tokens.

**Remediation actions:**

- Disable LLMNR and NetBIOS name resolution via Group Policy for Windows endpoints.
- Enforce SMB signing and restrict/disable NTLM where feasible.
- Enable MFA for interactive and privileged logins.
- Patch and harden endpoints; verify endpoint security/EDR signatures and configuration.

**Validation:**

- Verify the attacker IP can no longer be contacted from clients and that blocked traffic ceases.
- Confirm `janesmith` cannot authenticate with old credentials and that related sessions are terminated.

---

## Recommendations (prioritized)

1. **Immediate (0-7 days):** Disable LLMNR/NBNS, enable MFA for all users, block the attacker IP, reset compromised credentials.
2. **Short term (1-4 weeks):** Deploy 802.1X/NAC to prevent unauthorized devices, enable DHCP snooping & dynamic ARP inspection, implement port security on switches.
3. **Operational (1-3 months):** Add SIEM alerts for spikes in LLMNR/NBNS traffic and for unauthorised SMB authentication attempts; collect NetBIOS/LLMNR logs centrally.
4. **Strategic (3-12 months):** Move to credential vaulting for service accounts, reduce reliance on NTLM, and plan network segmentation for sensitive hosts.

---

## Detection rule suggestions (examples to implement in SIEM)

- **Alert 1:** Trigger when LLMNR/NBNS replies originate from a host that is not the DNS-authoritative server for the requested hostname and the reply is within X seconds of the query.
- **Alert 2:** Trigger when a host receives an LLMNR/NBNS reply and follows with an SMB authentication to the replying IP.
- **Alert 3:** Trigger on a sudden increase of `llmnr` or `nbns` traffic from a single IP in a short timeframe.

*(When implementing, tailor thresholds to network baselines and include source/destination enrichment.)*

---

## Impact assessment

- **Scope:** Single compromised user account observed (`janesmith`) and potential exposure to any hosts that attempted name resolution and connected to `192.168.232.215`.
- **Business impact:** High if `janesmith` had elevated privileges or access to sensitive data; medium otherwise.
- **Likelihood of further compromise:** Increased if credentials were reused or if NTLM relay was successful.

---

## Lessons learned

- LLMNR/NBNS enabled by default on endpoints can be abused quickly in local networks.
- Basic host/network monitoring for name-resolution anomalies and SMB authentication helped locate and validate the attack.
- Wireshark is an effective tool to trace the flow of the attack; however, automated detection (SIEM/EDR) is required to detect such attacks at scale.

**Action items:** disable LLMNR/NBNS, enable logging and alerts for name-resolution anomalies, deploy NAC, and enforce MFA.

---

## Appendix A — Artifacts & file list



- `screenshots/1_mistyped_query.png`
- `screenshots/2_llmnr_reply.png`
- `screenshots/3_attacker_connections.png`
- `screenshots/4_smb_username.png`
- `screenshots/5_``attacker_hostname.png`

---

## Appendix B — Wireshark filters & quick commands

- Filter for LLMNR/NBNS traffic: `llmnr || nbns`
- Filter by attacker IP: `ip.addr == 192.168.232.215`
- Filter for SMB2 NTLM negotiation: `smb2 || ntlmssp`

---

*Prepared by Muhammed Rizwan PR — lab analysis of Blue Team CTF "Poisoned Credential" challenge.*

