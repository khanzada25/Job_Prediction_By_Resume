# Job Title Prediction by Resume

> An NLP-powered machine learning project that **predicts the most suitable job title** for a candidate based on the text content of their resume. Also includes a deployable REST API for real-time predictions.

---

## 📌 Overview

This project applies Natural Language Processing (NLP) to analyze resume text and predict the most relevant job title. It trains a classification model on a labeled dataset of resumes mapped to job titles, and exposes a Flask API endpoint for integration into other applications.

---

## ✨ Features

- **Resume Text Analysis** — Parses and vectorizes resume content using NLP techniques
- **Job Title Prediction** — Predicts the best-fit job title from resume text
- **Multiple Model Support** — Trains and compares several ML classifiers
- **REST API** — Deployable Flask API (`job_predict_api.py`) for real-time predictions
- **Dataset Included** — Labeled CSV dataset with resume text and corresponding job titles

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Jupyter Notebook | Model development & analysis |
| Scikit-learn | ML model training & evaluation |
| NLTK / TF-IDF | Text preprocessing & vectorization |
| Flask | REST API server |
| Pandas / NumPy | Data handling |

---

## 📁 Repository Structure

```
Job_Prediction_By_Resume/
├── Job Title Prediction.ipynb        # Main notebook: EDA, preprocessing, training
├── job_predict_api.py                # Flask REST API for predictions
├── Job Prediction By Resume.csv      # Labeled dataset (resume text + job titles)
└── __pycache__/                      # Python cache files
```

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install scikit-learn pandas numpy flask nltk jupyter
```

### Run the Notebook
```bash
jupyter notebook "Job Title Prediction.ipynb"
```

### Start the Prediction API

```bash
python job_predict_api.py
```

The API will start at `http://localhost:5000`.

### API Usage

**Endpoint:** `POST /predict`

**Request Body:**
```json
{
  "resume": "Experienced software engineer with 5 years of Python and Django development..."
}
```

**Response:**
```json
{
  "predicted_job_title": "Software Engineer",
  "confidence": 0.87
}
```

---

## 📊 How It Works

1. **Text Preprocessing** — Resume text is cleaned, tokenized, and stop words are removed
2. **Feature Extraction** — TF-IDF vectorizer converts text into numerical features
3. **Model Training** — Multiple classifiers are trained (Logistic Regression, SVM, Random Forest, etc.)
4. **Prediction** — The best model predicts the most relevant job title

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

Made by [Muhammad Yasir](https://yasirportfolio.page.gd)
