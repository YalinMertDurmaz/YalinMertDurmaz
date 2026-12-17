<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Yalın Mert Durmaz — EE engineer · secure software · IT operations" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/yalinmertdurmaz"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Yal%C4%B1n%20Mert%20Durmaz-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://kaggle.com/yalnmertdurmaz"><img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-yalnmertdurmaz-20BEFF?style=flat-square&logo=kaggle&logoColor=white"></a>
  <a href="https://orcid.org/0009-0006-0829-9643"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-0009--0006--0829--9643-A6CE39?style=flat-square&logo=orcid&logoColor=white"></a>
</p>

```console
$ whoami
Yalın Mert Durmaz
Electrical & Electronics Engineer
MSc student · Süleyman Demirel University

$ cat ~/.profile
based-in  İzmir, Türkiye
works     remote, for a Germany-based
          occupational-safety
          engineering group
speaks    Turkish · English
          German (learning)
contact   via LinkedIn (link above)

$ cat ~/now
Building a security-first
customer document portal
MSc research: medical image analysis
IT operations
Internal tooling · automation
```

### Selected work

- **Secure customer document portal** — Django/PostgreSQL, tenant isolation, audit log, independent review workflow *(private)*
- **[Offline OCR mobile app for Turkish retail receipts](https://www.kaggle.com/writeups/yalnmertdurmaz/offline-ocr-for-turkish-receipts-on-mobile)** — graduation project (Python, Tesseract, React Native) · write-up with DOI 10.34740/kaggle/w/130200

### How I build

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/workflow-light.svg">
  <img alt="Workflow: Plan (written invariants) → Implement → Independent audit → if findings: Fix + regression test, then re-audit (max 2 rounds) → Gate + second-tool review → Merge" src="assets/workflow-light.svg" width="440">
</picture>
</div>

Quality through independent verification: the agent that writes a change never approves it. At most two audit rounds per change.

### Skill map

| Area | Evidence |
| --- | --- |
| **Engineering foundations** | Electrical & electronics engineering · MATLAB · OpenCV · Tesseract OCR · machine learning basics |
| **Backend** | Python · Django · PostgreSQL · SQL · uv |
| **Infrastructure & Ops** | Docker · Caddy · GitHub Actions · Git / GitHub · Microsoft 365 · Exchange · Intune · SAP Fiori · process automation · internal documentation |
| **Security practices** | Tenant isolation · immutable audit log · privacy-by-design ingest |
| **AI workflow** | AI-assisted engineering with independent verification (process above) |
| **Languages** | Code: Python · SQL · JavaScript · ABAP · MATLAB · HTML / CSS — Spoken: Turkish · English · German (learning) |

### Principles

1. **Allowlist over denylist.** Name what is permitted; refuse everything else.
2. **Fail closed.** Missing or invalid configuration stops the system instead of degrading it silently.
3. **Every fixed bug gets a regression test.** A finding is closed when a test proves it stays fixed.
4. **Independent review.** Whoever writes a change does not sign it off.
5. **Structural fixes over patches.** Remove the class of bug, not just the instance.

---

<p align="center"><sub>Contact: please reach me via LinkedIn.</sub></p>
