### Profile Types

- IT (Cyber Security, SysAdmin, SOC, Cloud, etc.)
- Non-IT (Accounting, HR, Sales, Marketing, etc.)

Profiles are **YAML files**, not hardcoded.

📁 Folder structure:

```
ats_profiles/
├── domains_index.yaml
├── core_en_ro.yaml
├── cyber_security.yaml
└── libraries/
    └── domains/
        ├── cyber_security.yaml
        ├── finance_accounting.yaml
        └── ...
```

---

### Domain Filter (IT / Non-IT)

Profiles are grouped using:

```yaml
# ats_profiles/domains_index.yaml
groups:
-id:it
-id:non_it

```

📸 
<img width="518" height="403" alt="image" src="https://github.com/user-attachments/assets/7e38368e-f0bd-4136-a640-3a3adb5c6e7a" />
<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/6cd94f2a-b9cb-4257-b1c0-b5bc3ec3708f" />

