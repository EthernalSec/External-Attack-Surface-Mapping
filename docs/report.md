# External Attack Surface Report (Lab)

## Executive Summary
An external reconnaissance scan was performed to identify internet-exposed services. Several open ports were discovered, including remote access and web services. Some ports were filtered, indicating the presence of network security controls; however, exposed services still represent potential entry points.

## Scope
- Target: `scanme.nmap.org`
- Date: 2026-01-01
- Activity: Non-intrusive port and service discovery only

## Findings

### Finding 1 — Internet-Exposed Remote Access (SSH)
- Port: 22/tcp
- State: Open
- Service: SSH
- Observed Version: OpenSSH 6.6.1p1 (Ubuntu)

**Risk:** High  
**Why it matters:** Remote administration exposed to the internet may be targeted for credential attacks and exploitation, especially if outdated or weakly configured.

**Recommendations:**
- Restrict SSH to trusted IPs (allowlist/VPN)
- Enforce strong authentication (keys + MFA where possible)
- Patch/upgrade OpenSSH packages

---

### Finding 2 — Internet-Exposed Web Service (HTTP)
- Port: 80/tcp
- State: Open
- Service: HTTP
- Observed Version: Apache httpd 2.4.7 (Ubuntu)

**Risk:** Medium–High  
**Why it matters:** Internet-facing web services are common entry points. Outdated web server software increases vulnerability exposure.

**Recommendations:**
- Patch/upgrade Apache and OS packages
- Enforce HTTPS and secure headers
- Perform routine web vulnerability scanning

---

### Finding 3 — Unnecessary/Unusual Exposed Services
- Port: 9929/tcp (nping-echo)
- Port: 31337/tcp (tcpwrapped)

**Risk:** High  
**Why it matters:** Non-essential services expand the attack surface. Unusual ports can indicate misconfiguration or risky exposure.

**Recommendations:**
- Confirm business need; disable if not required
- Restrict exposure via firewall rules
- Monitor and review for suspicious services

---

## Defensive Controls Observed
Multiple ports were filtered, suggesting firewall or filtering controls are present. Further validation is recommended to ensure only required services are reachable externally.

## Evidence
- Basic scan output: `evidence/nmap-output/nmap_basic.txt`
- Version scan output: `evidence/nmap-output/nmap_version.txt`

## Appendix: Raw Output Notes
(Include notable excerpts, not full sensitive logs, for public repos.)
