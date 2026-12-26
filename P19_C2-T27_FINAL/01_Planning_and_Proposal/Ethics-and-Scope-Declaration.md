# Ethics and Scope Declaration

**Project:** `P19` — Full Penetration Test on Metasploitable 2 (`C2-T27`)  
**Course:** CET231 Cyber & Information Security (Fall 2026), SU TECH

## Team Confirmations

The team confirms that:
- We will use only the systems and data listed in the Phase 1 proposal.
- We will work in an isolated lab where the project requires it.
- We will not collect, store, or share real personal data.
- We will not run live malware or real ransomware.
- We will obtain informed consent before any human-participant activity.
- We will not conduct real phishing against people outside the approved group.
- We will stop and contact the instructor if something goes wrong.

## Scope & Rules of Engagement

| Item | Details |
|------|---------|
| **Systems / data in scope** | Only the isolated Metasploitable 2 target VM and Kali Linux attacker VM on the local Host-Only subnet (`192.168.56.0/24`), containing synthetic/lab data only. |
| **Allowed actions** | Network/service enumeration, web app testing on the lab target, controlled exploitation via Metasploit or public PoCs, lab credential cracking, post-exploitation within the target VM, and remediation testing on a cloned/snapshot VM. |
| **Prohibited actions** | Any scanning or exploitation outside the isolated lab, enabling bridged/internet access on the target, DoS/flooding, custom malware/ransomware, social engineering, or accessing real personal/production data. |
| **Data handling** | Evidence and reports use synthetic lab data only, are stored in a restricted team workspace shared only with the team and instructor, and are removed after grading completes. |
| **Stop rule** | If a system is damaged, data is exposed, or a test affects others, stop immediately and contact the instructor. |

## Out of Scope

- Any system, network, or data outside the isolated lab, including the internet and university networks.
- Denial-of-service or flooding attacks, custom malware or ransomware, and social engineering.
- Real personal or production data, and any bridged or internet-connected configuration of the target.

## Assumptions & Constraints

- **Assumption:** The Host-Only network stays isolated, and VM snapshots are available to restore the target after crashes.
- **Assumption:** The target contains only built-in synthetic data and test accounts.
- **Constraint:** All work must fit the Week 8–14 timeline around other coursework and exams, with 35 hours per member.
- **Constraint:** Results come from one intentionally vulnerable VM, so findings are not generalised to production systems.

> **Verification Note (2026-12-19):** Raw exploitation logs in `Evidence/03_Exploitation/` record `192.168.1.13` (attacker) and `192.168.1.17` (target) rather than `192.168.56.0/24`. The team should confirm the VM adapter isolation mode (e.g., isolated Host-Only/Internal subnet) and document any lab IP change before final submission and viva.
