<div align="center">

<img src="static/images/logo.png" alt="SparkAI Logo" width="110" />

# SparkAI — Student Performance Prediction & Recommendation System

**AI-powered academic analytics, early risk detection, interactive dashboards, PDF reporting, and study guidance built with Flask & Scikit-learn.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.5.2-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Gunicorn](https://img.shields.io/badge/Gunicorn-21.2.0-499848?style=for-the-badge&logo=gunicorn&logoColor=white)](https://gunicorn.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](Dockerfile)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](#license)

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/anuragkumarmishra2005/Student-Performance-Prediction)

[Features](#-key-features) • [Architecture](#-system-architecture) • [ML Pipeline](#-machine-learning--scoring-system) • [Quick Start](#-quick-start) • [Cloud Deployment](#-deployment) • [Demo Credentials](#-demo-credentials)

</div>

---

## ✨ Overview

**SparkAI** is a full-stack academic intelligence platform that predicts end-term student scores, classifies performance tiers, flags at-risk learners early, and delivers actionable study recommendations across three role-based portals (**Admin**, **Teacher**, and **Student**).

Even if pre-trained model artifacts are absent, the prediction engine gracefully falls back to a calibrated weighted formula so the web app never breaks in fresh deployments.

---

## 🚀 Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 AI Performance Predictor</h3>
      <ul>
        <li>Predicts <b>End-term score (0–40)</b> and overall performance tier using Random Forest models.</li>
        <li>Engineered features include score ratios, study efficiency, and attendance-study interaction.</li>
        <li>Includes instant prediction access at <code>/predict</code> without requiring login.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📊 Role-Based Dashboards</h3>
      <ul>
        <li><b>Admin:</b> Manage users, bulk-import students via CSV, and inspect database records.</li>
        <li><b>Teacher:</b> Class analytics, risk indicators, Chart.js distributions, and CSV exports.</li>
        <li><b>Student:</b> Personal score breakdown, AI recommendations, history timeline, and PDF reports.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>💬 Academic AI Chatbot</h3>
      <ul>
        <li>Interactive study assistant at <code>/chatbot</code> for attendance, GPA, and exam planning tips.</li>
        <li>Quick-action prompts, conversation tracking, and chat export support.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📄 Automated PDF Reports</h3>
      <ul>
        <li>One-click student progress report generation powered by <b>ReportLab</b>.</li>
        <li>Includes student profile, 100-mark score breakdown, risk tier, and personalized next steps.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🧭 System Architecture

```mermaid
flowchart LR
    U[Browser / Client] --> F[Flask 3.0 + Gunicorn]
    F --> AUTH[Role-Based Auth<br/>Admin · Teacher · Student]
    F --> ML[ML Prediction Engine<br/>RandomForest + Fallback]
    F --> CHAT[Academic AI Chatbot]
    F --> PDF[ReportLab PDF Generator]
    AUTH --> DB[(SQLite<br/>student_system.db)]
    ML --> DB
    ML --> ART[(ml_model/*.joblib)]
```

---

## 🧠 Machine Learning & Scoring System

### 100-Mark Assessment Breakdown

| Component | Max Marks | Weight | Source |
| :--- | :---: | :---: | :--- |
| 📄 Assignments | 10 | 10% | Input |
| 📝 Midterm | 20 | 20% | Input |
| 🧪 Internal Score | 30 | 30% | Input |
| 🎓 End-term | 40 | 40% | **ML Predicted** |

### Performance & Risk Classification

| Category | Total Score (100) | Risk Level | Trigger Rules |
| :--- | :---: | :---: | :--- |
| 🟢 **Excellent** | 80 – 100 | Low Risk | High scores & attendance |
| 🔵 **Good** | 70 – 79 | Low Risk | Solid overall standing |
| 🟡 **Average** | 60 – 69 | Medium Risk | Total score `< 70` or Attendance `< 75%` |
| 🔴 **Needs Improvement** | `< 60` | High Risk | Total score `< 60` or Attendance `< 60%` |

> **Resilient Fallback:** When trained `.joblib` artifacts are unavailable, SparkAI computes `Predicted End-term = (Academic Scores × 70%) + (Attendance × 30%)`, where `Academic Scores = Assignments + Midterm + Internal` (max 60 marks).

---

## ⚡ Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/anuragkumarmishra2005/Student-Performance-Prediction.git
cd Student-Performance-Prediction
```

### 2. Create a virtual environment & install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Train ML models & start the server

```bash
python model_train.py
gunicorn app:app --bind 0.0.0.0:5000
```

*(For local development, you can also run `python app.py` or `python start_app.py`.)*

Open **http://127.0.0.1:5000** in your browser. To seed sample student records for testing, visit **`http://127.0.0.1:5000/add-sample-data`**.

---

## ☁️ Deployment

### Option A: One-Click Deploy on Render
This repository includes a pre-configured [`render.yaml`](render.yaml) Blueprint that installs dependencies, runs `model_train.py`, generates a secure `SECRET_KEY`, and launches **Gunicorn**.

Click the **Deploy to Render** button at the top of this README, or connect `anuragkumarmishra2005/Student-Performance-Prediction` as a new Blueprint in your Render dashboard.

### Option B: Docker

```bash
docker build -t sparkai-app .
docker run -p 5000:5000 -e SECRET_KEY=change-me sparkai-app
```

---

## 🔑 Demo Credentials

| Role | Username | Password | Notes |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` | Auto-created on startup |
| **Teacher** | `teacher` | `teacher123` | Auto-created on startup |
| **Student** | `student101` | `student123` | Available after visiting `/add-sample-data` (`student101`–`student110`) |

---

<details>
<summary><b>🗂️ Project Structure & Database Schema</b> (click to expand)</summary>

### Project Structure

```text
Student-Performance-Prediction/
├── app.py                  # Main Flask application & routes
├── model_train.py          # Random Forest training & feature engineering
├── database_setup.py       # Standalone SQLite initialization script
├── start_app.py            # Interactive startup launcher
├── student_data.csv        # Sample training & bulk-import dataset
├── requirements.txt        # Pinned Python dependencies
├── Procfile                # WSGI process command for PaaS hosting
├── render.yaml             # Render Blueprint deployment config
├── Dockerfile              # Production container image (Gunicorn)
├── ml_model/               # Serialized Scikit-learn model artifacts
├── database/               # SQLite database storage
├── templates/              # Jinja2 HTML templates (13 views)
└── static/                 # CSS, images, and Lottie animations
```

### Database Tables (`database/student_system.db`)

- **`users`**: `id`, `username`, `password` (Werkzeug hash), `role` (`admin` / `teacher` / `student`), `roll_no`
- **`students`**: `roll_no`, `name`, `attendance`, `assignments_score`, `midterm_score`, `internal_score`, `final_score`, `study_hours`, `performance`
- **`prediction_history`**: `id`, `roll_no`, `assignments_score`, `midterm_score`, `internal_score`, `predicted_endterm`, `total_score`, `predicted_label`, `date_time`

### CSV Bulk Upload Format

```csv
roll_no,name,attendance,assignments_score,midterm_score,internal_score,final_score,study_hours,performance
101,John Doe,85,9,17,25,32,3,Good
102,Jane Smith,92,9,18,28,36,3,Excellent
```

</details>

---

## 🤝 Contributing & License

Contributions, issues, and feature requests are welcome!

- **Maintainer:** [@anuragkumarmishra2005](https://github.com/anuragkumarmishra2005)
- **Original Project Credits:** Built from the SparkAI Final Year Engineering Project (Rakesh G, K.R. Mangalam University) using Flask, Scikit-learn, Tailwind CSS, Chart.js, and ReportLab.

### License

Distributed under the **MIT License**. See the original license terms below:

<details>
<summary>View MIT License</summary>

```text
MIT License

Copyright (c) 2026 RAKESH G

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
