# EDS_TUPM-26-XXXX_Jorvina

# AIM-02: Acoustic Anomaly Detection

Topic ID: `AIM-02` (Acoustic Anomaly Detection)  
Repository: `EDS_TUPM-26-XXXX_Jorvina`  
Author: Benedict Caesar P. Jorvina (`TUPM-26-XXXX`)

An engineering data-analytics web application built with Flask, NumPy, Pandas and Matplotlib to compare nominal and anomalous acoustic feature data, built on the Lab10 Flask authentication project.

---

## 1. Dataset Source, Variables, and Unique Filter

Dataset Name: `TODO`  
Dataset URL: `TODO`  
Provider & License: `TODO` (state the license or terms of use)  
Acquisition Mechanism: `TODO` (manual download or script) and saved to `data/` (ignored by Git)

Required Variables & Units:

- `TODO label column` *(0 nominal, 1 anomalous)*
- `TODO feature X` *(unit)*
- `TODO feature Y` *(unit)*

Unique Filter:

1. `TODO` (e.g., one machine type or channel)
2. Data cleaning: numeric type enforcement, removal of missing rows and exact duplicates (see `analysis/pipeline.py`)

Set the file name, column names and filter in the `CONFIG` block at the top of `analysis/pipeline.py`.

---

## 2. Retained Lab10 Components vs. New Extensions

Backend & Routing (`app.py`): RETAINED | Flask routes, flash alerts, `login_required`. ADDED | `/dashboard`, `/dataset`, `/about`, `/run-analysis`, and the protected `/protected-static/<file>` route.

Database & Models (`models.py`): RETAINED | Flask-SQLAlchemy with SQLite and Flask-Login. ADDED | `full_name` and Werkzeug password hashing.

Forms & Security (`forms.py`): RETAINED | Flask-WTF forms. ADDED | password confirmation, duplicate-email check, global CSRF protection, POST-only logout, `SECRET_KEY` read from `.env`.

Data Pipeline (`analysis/pipeline.py`): ADDED | cleaning, NumPy statistics (mean, median, std, var), Pearson r, Tukey-fence spike flags, group comparison and Matplotlib charts exported to `outputs/`.

Templates & UI (`templates/`): RETAINED | Bootstrap 5 `base.html`. ADDED | `home`, `about`, `dataset`, `dashboard` pages.

---

## 3. Run Locally

```
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
copy .env.example .env          # then edit SECRET_KEY
# put your dataset in data/ and edit CONFIG in analysis/pipeline.py
python -m analysis.pipeline     # optional: run the analysis from the terminal
python app.py                   # open http://127.0.0.1:5000
```
