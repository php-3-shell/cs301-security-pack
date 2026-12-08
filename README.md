# CS301 Basics of Information Security – Team Artefacts

**Team:** php3shell · **Members:** Egon Hashani (`eszvc`), Vesanja Bregasi (`anja820`), Efe (`A-Efe24`) · **Coordinator:** Egon Hashani
**Repository:** https://github.com/php-3-shell/cs301-security-pack
**Case:** MUDT AI Learning Assistant and Management Platform (hybrid on-premises / cloud, Session 1 slides 5 and 8)
**Review version:** EPA-IS-1 and EPA-IS-3 v0.1 (2026-10-30) · EPA-IS-2 v0.2, revised after Sessions 5–7 (2026-12-07)

Analysis chain: **Assess** (assets → threats → risks) → **Protect** (authentication → metadata transfer → trust zones and controls) → **Investigate** (incident INC-2026-001 → root causes → remediation).
All IDs are shared across files: assets `E1–E11`/`S1–S22`, components `SYS-1–SYS-16`, zones `Z0–Z5`, attack paths `AP1–AP8`, risks `R1–R12`, zone flows `F1–F14`, controls `CTL-01–CTL-22`, control tests `T-01–T-22`, evidence `EV-01–EV-11`, root causes `RC1–RC6`, actions `RM-01–RM-16`.

## Artefacts

| EPA / Story | Pts | Artefact | Owner | Reviewer | Status |
|---|---|---|---|---|---|
| EPA-IS-1 · US-1.1 Identify critical assets | 5 | `EPA-IS-1/A1-1_Risk_Concept_Map.docx`, `EPA-IS-1/A1-2_Asset_Register.xlsx` | Efe | Egon | Review |
| EPA-IS-1 · US-1.2 Threats and attack paths | 8 | `EPA-IS-1/A1-4_Threat_Model.docx` | Vesanja | Efe | Review |
| EPA-IS-1 · US-1.3 Prioritise risks | 8 | `EPA-IS-1/A1-3_Risk_Register.xlsx` | Egon | Vesanja | Review |
| EPA-IS-2 · US-2.1 Authenticate component communication | 8 | `EPA-IS-2/A2-1_Secure_API_Authentication.docx` | Vesanja | Efe | Accepted (PR #3) |
| EPA-IS-2 · US-2.2 Secure metadata transfer | 8 | `EPA-IS-2/A2-4_Secure_Metadata_Transfer.docx` | Egon | Vesanja | Accepted (PR #1) |
| EPA-IS-2 · US-2.3 Trust zones and layered architecture | 13 | `EPA-IS-2/A2-2_Trust_Architecture.docx`, `EPA-IS-2/A2-3_Control_Matrix.xlsx` | Efe | Egon | Accepted (PR #4) |
| EPA-IS-3 · US-3.1 Reconstruct attack timeline | 8 | `EPA-IS-3/A3-1_Incident_Timeline.xlsx` | Vesanja | Efe | Review |
| EPA-IS-3 · US-3.2 Determine root causes | 8 | `EPA-IS-3/A3-2_Root_Cause_Review.docx` | Egon | Vesanja | Review |
| EPA-IS-3 · US-3.3 Recommend corrective actions | 5 | `EPA-IS-3/A3-3_Remediation_Roadmap.xlsx` | Efe | Egon | Review |

Points: Egon 24 · Vesanja 24 · Efe 23 · total 71 (one story per epic each). Task breakdown (27 tasks), branches and contribution log: `00-Delivery/CS301_Agile_Delivery_Templates_EPA_filled.docx`.
Each artefact file has exactly one owner, so every member's work is visible in their own commits. Controls referenced by US-2.1 and US-2.2 are listed in the shared control matrix `A2-3` (owner: Efe). Besides the control matrix, `A2-3` holds the Session 5 **control map** (risk → objective → preventive/detective/corrective controls → evidence → residual risk), the **tests & evidence** list and the risk × control coverage.
Supporting file: `EPA-IS-2/MUDT_Data_Control_Map.html` – interactive one-page view of the EPA-IS-2 design (built from v0.1; its gap list is resolved in v0.2).
Diagrams (`*.png`) are embedded in the documents and kept as separate files. `00-Delivery/original/` is the unmodified lecturer template.

## Git workflow (each student commits their own tasks)

Edit the `.docx`/`.xlsx` files directly in Word, LibreOffice or OnlyOffice. Word and Excel files cannot be merged by Git, so only the file's owner edits it; reviewers leave comments in the file or on the pull request.

Commit pattern: `[EPA-IS-x][US-x.y][TASK-x.y.z] action: concise description`

```bash
git checkout -b feature/us-1-1-assets
git add EPA-IS-1/A1-2_Asset_Register.xlsx
git commit -m "[EPA-IS-1][US-1.1][TASK-1.1.2] add: asset register with CIA rationale"
git push -u origin feature/us-1-1-assets      # open PR; the reviewer approves (TASK-x.y.3)
```

After merging, write the short SHA / PR number into the task table and contribution log, then tag the review version:
`git tag sprint-1-review` (Week 4) · `sprint-2-review` (Week 8) · `sprint-3-final` (Week 12).

## Open items before submission

- [ ] Export PDFs (checklist requires them): open each `.docx`/`.xlsx` and choose *File → Export as PDF*. They couldn't be generated automatically because LibreOffice Writer/Calc aren't installed (`sudo dnf install libreoffice-writer libreoffice-calc`, then `soffice --headless --convert-to pdf <file>`).
- [ ] Each reviewer checks their assigned stories (see table), then everyone commits their own tasks using the workflow above.
- [ ] Complete the sprint retrospective table at each sprint review.
- [x] Epic 2 revised after Sessions 5–7 (v0.2, 2026-12-07): control map, negative tests, OIDC + PKCE and token validation, crypto and key management, physical layer, flows F11–F14.
- [x] Each EPA-IS-2 owner reviews the v0.2 changes in their own file and commits them on their feature branch (Vesanja: A2-1 · Egon: A2-4, A1-3 · Efe: A2-2, A2-3, diagram).
- [ ] Create the tag `sprint-2-review` before the Week 8 lesson; `sprint-1-review` was never created.
- [ ] Epic 3 is drafted early; update it after the Week 9–11 lessons (attacks, evidence, response).

## Notes

- Incident INC-2026-001 is a **simulated exercise** based on lecture slides 25–28; IPs, names and hashes are fictitious.
- Vulnerabilities are design hypotheses, not confirmed findings (assumption A6). Asset owners are roles to be confirmed with MUDT.
- AI use: drafted with AI support (encouraged by the lecturer); every member reviewed and can explain their own stories.
