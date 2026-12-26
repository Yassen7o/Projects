# 🛡️ Full Penetration Test on Metasploitable 2 — Final Deliverable

**Elsewedy University of Technology (SU TECH)**  
*Faculty of Engineering Technology — Cybersecurity Engineering*  
**Course:** CET231 Cyber & Information Security | **Semester:** Fall 2026  
**Project Code:** `P19` | **Track:** Track G — Ethical Hacking & Penetration Testing  
**Team Name:** `C2-T27` | **Lab Group:** `C2`  
**Team Leader:** Mahmoud Ali Abdullah (`250104029`)

---

## 📦 Key Final Deliverables

- **Final PDF Report:** [`Report/CET231_P19_C2-T27_Final_Report.pdf`](Report/CET231_P19_C2-T27_Final_Report.pdf)
- **Presentation Slides (16:9, 11 Slides):** [`Presentation/CET231_P19_C2-T27_Presentation.pdf`](Presentation/CET231_P19_C2-T27_Presentation.pdf)
- **Master Evidence Integrity Manifest:** [`MASTER_SHA256SUMS.txt`](MASTER_SHA256SUMS.txt)

---

## 👥 Team Members & Verified Deliverables (`C2-T27`)

| # | Member | ID | Role | Folder | Key Verified Results | Hours |
|---|--------|----|------|--------|----------------------|-------|
| 1 | **Mahmoud Ali Abdullah** | `250104029` | Team Leader & Recon/Scanning Lead | `02_Recon_Mahmoud/` | Full 65,535 TCP (**30 open**), `-sC -sV -O`, Top 100 UDP (**7 exposed**) | 35 |
| 2 | **Essam Ashraf** | `250102384` | Vulnerability Assessment Lead | `03_Vulnerability_Assessment_Essam/` | **20 confirmed vulnerabilities** (12 Critical, 5 High, 2 Medium, 1 Low), 6 FPs filtered | 35 |
| 3 | **Yassen Mohamed** | `250101557` | Exploitation Lead | `04_Exploitation_Yassen/` | **8 exploited/accessed** (`VA-01`–`06`, `VA-13`, `VA-14`), PCAP, `TC-04`, `TC-05`, `sha256sums.txt` | 35 |
| 4 | **Ziad Hesham** | `250100916` | Post-Exploitation, Hardening & QA Lead | `05_Post_Exploitation_Hardening_QA_Ziad/` | **2 independent root paths** (`VA-01` & `VA-02`), John cracking (`msfadmin`, `user`, `service`, `postgres`), remediation checks, QA checksum verification | 35 |

**Total Effort:** 140 hours (35 hours × 4 members)

---

## 📂 Complete Package Structure

- `01_Planning_and_Proposal/` — Proposal, Gantt timeline, roles, KPIs, risk register, ethics & scope declaration
- `02_Recon_Mahmoud/` — Complete Nmap 7.99 `.nmap`, `.gnmap`, and `.xml` outputs
- `03_Vulnerability_Assessment_Essam/` — Master 20-finding CVE/CVSS v3.1 summary & false-positive triage log
- `04_Exploitation_Yassen/` — Complete `03_Exploitation_FINAL` package (spool logs, PoCs, screenshots, PCAP, `TC-04`, `TC-05`, containment note, `sha256sums.txt`)
- `05_Post_Exploitation_Hardening_QA_Ziad/` — `REMEDIATION_HARDENING_QA_SECTION.pdf` + 9 terminal/QA screenshots
- `Report/` — `CET231_P19_C2-T27_Final_Report.pdf`
- `Presentation/` — `CET231_P19_C2-T27_Presentation.pdf`
- `MASTER_SHA256SUMS.txt` — Unified SHA-256 manifest covering every file in the deliverable

---

## ⚠️ Note on Authenticity

Every scan, vulnerability score, exploit log, packet capture, screenshot, checksum, report, and slide deck in this package comes **100% from Team `C2-T27`'s own verified work** across all four members. Nothing from any external repository's evidence, PDFs, or presentations is included.
