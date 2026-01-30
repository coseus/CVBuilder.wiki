## High-Level Runtime Flow

```mermaid
flowchart TB
  UI[Streamlit UI] --> CV[cv dict]
  UI --> PM[Profile Manager]
  PM --> PROFILES[YAML Profiles & Libraries]

  UI --> JD[Job Description]
  JD --> JDO[jd_optimizer]
  JDO --> STATE[jd_state per job hash]

  UI --> OPT[ATS Optimizer]
  UI --> HELP[ATS Helper]
  UI --> DASH[ATS Dashboard]

  UI --> EXP[Exporters]

```

---

## Folder Responsibilities

```
components/   UI logic only
utils/        business logic
ats_profiles/data (YAML)
exporters/    PDF/DOCX/TXT
```

Clear separation → easy debugging.

---