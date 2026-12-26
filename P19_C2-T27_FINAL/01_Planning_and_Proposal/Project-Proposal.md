# Project Proposal — Phase 1

- **Institution:** Elsewedy University of Technology (SU TECH) — Faculty of Engineering Technology, Cybersecurity Engineering
- **Course:** CET231 Cyber & Information Security (Fall 2026)
- **Project Code:** `P19`
- **Project Title:** Full Penetration Test on Metasploitable 2
- **Track:** Track G — Ethical Hacking & Penetration Testing
- **Team Name:** `C2-T27` | **Lab Group:** `C2`
- **Team Leader:** Mahmoud Ali Abdullah (`250104029`)
- **Prepared By:** Mahmoud Ali Abdullah (`250104029`), Essam Ashraf (`250102384`), Yassen Mohamed (`250101557`), Ziad Hesham (`250100916`)
- **Date:** 4 December 2026

## 1. Problem Statement

Metasploitable 2 is a deliberately vulnerable Ubuntu 8.04 virtual machine that mirrors the weaknesses found in poorly maintained real-world servers: outdated network services, weak or default credentials, vulnerable web applications, and misconfigured privilege controls. Organisations and students who lack a structured, repeatable penetration test cannot reliably tell which of these weaknesses are exploitable, how severe they are, or how to fix them. This project performs a full, standards-based penetration test of Metasploitable 2 inside an isolated lab, from enumeration to root-level post-exploitation, and verifies the fixes on a cloned snapshot.

## 2. Measurable Objectives

- **O1:** Enumerate the target with full TCP and UDP Nmap scans and deliver a complete service, version, and OS inventory by Checkpoint 1 (Week 11).
- **O2:** Run automated (OpenVAS/Nessus) and web (Nikto, Burp Suite) scans, manually validate false positives, map each confirmed finding to a CVE, and rate it with CVSS v3.1 by Checkpoint 2 (Week 12).
- **O3:** Successfully exploit at least 6 vulnerabilities across multiple services and web applications, each with timestamped logs and proof-of-concept evidence, by Checkpoint 2 (Week 12).
- **O4:** Achieve root through two independent privilege-escalation paths and document post-exploitation findings, including credential and hash results, by Week 13.
- **O5:** Apply remediation on a cloned snapshot, re-test every exploited finding, and report the before/after results with SHA-256 hashes of key evidence files in the final report (Week 13).

## 3. Methodology & Standards

- **Primary Framework:** PTES (Penetration Testing Execution Standard)
- **Supporting Standards:** NIST SP 800-115, OWASP WSTG v4.2, CVSS v3.1

### Main Steps
1. **Pre-engagement:** Define scope and rules of engagement, build the isolated VirtualBox lab, and take clean snapshots.
2. **Intelligence gathering:** Host discovery, full TCP/UDP Nmap scans, banner grabbing, and NSE enumeration.
3. **Vulnerability analysis:** OpenVAS/Nessus and Nikto scans, manual false-positive validation, CVE mapping, and CVSS v3.1 scoring.
4. **Exploitation:** Exploit at least 6 vulnerabilities with Metasploit and public PoCs, logging every command and timestamp.
5. **Post-exploitation:** Two independent root escalation paths, credential and hash collection, and offline cracking.
6. **Remediation and re-test:** Harden a cloned snapshot and verify that each exploited finding is fixed.
7. **Reporting:** Compile the report with findings, CVSS ratings, evidence hashes, and remediation advice.

## 4. Expected Deliverables

- Yaqeen team/project registration confirmation (Week 8)
- Phase 1 Proposal PDF (`CET231_P19_C2-T27_Phase1.pdf`, Week 10)
- Full TCP/UDP Nmap scan results & service inventory (Week 11)
- Draft report with vulnerability assessment, CVSS v3.1 table, and 6+ exploitations (Week 12)
- Final report + evidence artefact package with SHA-256 hashes (Week 13)
- 10-minute live demo slides & individual viva readiness (Week 14)
