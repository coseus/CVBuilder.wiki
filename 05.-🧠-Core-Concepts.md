## 1. Single CV State

All data lives in **one dictionary**:

```python
st.session_state.cv
```

This includes:

- Personal info
- Summary bullets
- Skills
- Experience & education
- ATS profile
- Job description & analysis
- Export settings

**Why:** guarantees consistency across UI & exports.

---

## 2. Single Job Description (Source of Truth)

```python
cv["job_description"]
```

Used by:

- ATS Optimizer
- Job Description Analyzer
- ATS Helper
- ATS Score Dashboard

No duplicate inputs. No desync.

---

## 3. ATS Profiles vs Domain Libraries

### ATS Profile

Defines *who you are*:

- job titles
- custom keywords
- verbs / metrics
- domain

### Domain Library

Defines *how that domain speaks*:

- standardized keywords
- common tools
- domain-specific metrics

### Merge order (critical)

```
Core Library
→ Domain Library
→ Selected Profile
```

Later layers override earlier ones.

---

## 4. Domains Index (UI-only)

`domains_index.yaml` is used **only for UI filtering**:

- IT / Non-IT
- profile grouping
- friendly labels

It does **not** affect scoring logic.

---

## 5. Explainable ATS Scoring

No black box:

- keyword coverage %
- present vs missing
- bucket-level visibility
- actionable suggestions