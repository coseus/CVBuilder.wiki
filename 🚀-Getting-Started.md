## Local (Streamlit)

```bash
gitclone https://github.com/coseus/CVBuilder.git
cd CVBuilder

python -m venv .venv
source .venv/bin/activate# Linux
# or .venv\Scripts\activate (Windows)

pip install -r requirements.txt
streamlit run app.py
```

---

## Streamlit Cloud

1. Push repo to GitHub
2. Streamlit Cloud → New app
3. Entry point: `app.py`
4. Deploy

⚠️ Cloud filesystem is ephemeral (expected).

---

## Desktop Executables

### Windows

```bash
pip install -r requirements.txt
pip install -r requirements-build.txt
py -m PyInstaller cvbuilderats_windows.spec --noconfirm --clean
```

### Linux

```bash
pip install -r requirements.txt
pip install -r requirements-build.txt
python3 -m PyInstaller cvbuilderats_linux.spec --noconfirm --clean
chmod +x dist/CVBuilder
```

---

