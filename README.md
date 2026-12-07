# AIM-02: Acoustic Anomaly Detection

## COMPROG Activity 10 – Flask Research Web Application

### Project Overview
This project explores acoustic anomaly detection using industrial fan recordings from the MIMII DUE dataset.

The application extracts measurable audio features and presents descriptive statistics, graphs, and animated visualizations through a Flask web application.

### Dataset Source
MIMII DUE Dataset:
https://zenodo.org/records/4740355

### Extracted Acoustic Features
- RMS Energy
- Spectral Centroid
- Zero-Crossing Rate
- 13 Mel-Frequency Cepstral Coefficients (MFCCs)
- Sample Rate
- Recording Duration

### Technologies Used
- Python
- Flask
- Flask-Login
- Flask-WTF
- Flask-SQLAlchemy
- Pandas
- NumPy
- Librosa
- Matplotlib
- SoundFile
- SQLite
- HTML and CSS

### Application Features
1. Home Page
2. User Registration
3. User Login
4. Protected Research Dashboard
5. Dataset and Analysis Page
6. About and Methodology Page
7. Sign Out

### Project Outputs

Numerical Results:
- outputs/tables/acoustic_features.csv

Static Graphs:
- static/graphs/label_distribution.png
- static/graphs/rms_comparison.png
- static/graphs/spectral_centroid.png

Animated Visualizations:
- static/animations/rms_animation.gif
- static/animations/acoustic_features_animation.gif

### Installation and Setup

1. Create a virtual environment:
   python -m venv venv

2. Activate the environment:
   .\venv\Scripts\Activate.ps1

3. Install dependencies:
   pip install -r requirements.txt

4. Start the application:
   python app.py

5. Open:
   http://127.0.0.1:5000

### Database
The application uses SQLite.
Database location: instance/app.db

### Regenerating Research Outputs
Run:
- python analysis.py
- python visualizations.py

### Security
- Password hashing
- Login authentication
- Protected dashboard and analysis routes
- CSRF protection
- POST-based sign out

### Research Limitations
This application performs feature extraction, descriptive analysis, and visualization. It does not currently train a machine learning classifier or independently predict equipment faults.

The normal and anomaly labels are provided by the original dataset.

### Author
Jorvina

COMPROG Activity 10
AIM-02: Acoustic Anomaly Detection
