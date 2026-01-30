### Single Source of Truth (Job Description)

CVBuilder uses **ONE Job Description field**:

```python
cv["job_description"]
```

This field is shared across:

- ATS Optimizer
- Job Description Analyzer
- ATS Helper
- ATS Score Dashboard

✔ No duplicate copy-paste

✔ Always in sync

---

### Profile Merge Order

Profiles are merged in a strict, predictable order:

```
Core Library → Domain Library → Selected Profile
```

This ensures:

- Consistent terminology
- Domain-specific accuracy
- User overrides always win