# Risk Assessment & Mitigation Plan

**Project:** `P19` — Full Penetration Test on Metasploitable 2 (`C2-T27`)

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Technical:** An exploit crashes a service or destabilizes the target VM | High | Low | Take a clean VM snapshot before every test, revert when needed, and record any service crash in the test log. |
| **Schedule:** Overlapping exams and coursework slow down lab tasks or report writing | Medium | High | Track weekly internal targets aligned with Checkpoints 1 and 2 and maintain a buffer before Week 13. |
| **Ethics / Scope:** Accidental traffic leaves the lab or targets an unauthorized host | Low | High | Keep adapters strictly Host-Only (`192.168.56.0/24`), verify network configuration before scanning, and apply the stop rule. |
| **Evidence:** Missing logs, timestamps, or unrepeatable test results | Medium | High | Store raw outputs per finding ID, record exact commands and timestamps, and compute SHA-256 hashes for key evidence. |
| **Team:** Uneven workload or weak explanation of an artefact during the viva | Medium | High | Divide technical artefacts clearly in the contribution plan and run a practice Q&A before Week 14. |
