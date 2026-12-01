# Fake News Detection System — Daily Training Diary

**Student:** Navdeep Singh  
**Programme:** B.Tech. Computer Science and Engineering  
**Institute:** Guru Nanak Dev Engineering College, Ludhiana  
**Project:** Fake News Detection System  
**Duration:** 4 Weeks (20 working days)  
**Project repository:** [Fake-News-Detection](https://github.com/Navdeep2810s/Fake-News-Detection)  
**Live frontend:** https://fakevsrealnews.netlify.app/  
**Backend API:** https://fake-news-detection-sz5o.onrender.com/

> **Editing note:** This diary is a project-based draft prepared from the available project structure and source code. Add your actual training dates, mentor/institute details, screenshots, test outputs and any changes you personally completed. Do not present a planned activity as completed unless it matches your actual work.

## About the project

The Fake News Detection System is a web application that classifies submitted news text as **Real News** or **Fake News** using a supervised machine-learning pipeline. The model training code combines labelled fake and real news datasets, cleans text, converts text into numerical features using TF-IDF, and trains a Logistic Regression classifier. A Flask API loads the saved model and vectorizer, accepts prediction requests, and returns a label and confidence score. The application also supports TXT/PDF upload and provides prediction statistics through a dashboard.

## Technology stack

- **Frontend:** React, Vite, React Router, Axios, Chart.js / react-chartjs-2, React Icons, Framer Motion.
- **Backend:** Python, Flask, Flask-CORS.
- **Machine learning:** pandas, scikit-learn, TF-IDF, Logistic Regression, joblib.
- **Data and utilities:** CSV datasets, SQLite, PyPDF2.
- **Deployment:** Netlify (frontend) and Render (backend).

## Four-week plan

| Week | Focus | Days |
|---|---|---|
| 1 | Problem understanding, requirements, datasets and text preparation | 1–5 |
| 2 | Feature extraction, model training, evaluation and model persistence | 6–10 |
| 3 | Flask API, database, frontend integration and file upload | 11–15 |
| 4 | Dashboard, testing, deployment, documentation and review | 16–20 |

## Daily entry format

Each day records the objective, concepts studied, practical work, challenges, key learning, reflection and next-day plan. Replace generic reflections with your own observations and attach evidence where available.

## Project links

- [Source code repository](https://github.com/Navdeep2810s/Fake-News-Detection)
- [Live frontend](https://fakevsrealnews.netlify.app/)
- [Backend service](https://fake-news-detection-sz5o.onrender.com/)
