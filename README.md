# Scam Sentry – AI-Powered Job Risk Scanner

An intelligent job-risk screening platform that helps job seekers identify potentially fraudulent job advertisements using Natural Language Processing (NLP), Machine Learning, Optical Character Recognition (OCR), and explainable rule-based analysis.

## Overview

Scam Sentry is a web-based application designed to help job seekers evaluate the credibility and potential risks associated with online job advertisements.

Users can paste job descriptions or upload documents and images for analysis. The platform evaluates suspicious patterns, identifies potential red flags, and generates an evidence-based risk assessment with explanations and recommended actions.

In addition to individual job analysis, the platform provides automated job scanning from public job sources, a risk-monitoring dashboard, and CV-based job relevance matching.

Rather than making absolute fake-or-genuine claims, Scam Sentry presents four risk levels:

- 🚨 **Critical** – Strong indicators requiring immediate caution.
- 🔴 **High** – Multiple significant warning signs.
- 🟡 **Medium** – Some suspicious or unverifiable indicators.
- 🟢 **Low** – Limited or no significant warning signs detected.

## Key Features

### 1. Job Advertisement Analysis
- Analyse job advertisements by pasting text.
- Upload job advertisements in PDF and image formats.
- Extract text from uploaded documents using OCR.
- Identify suspicious patterns and potential fraud indicators.
- Generate risk assessments with supporting evidence.
- Display risk categories, confidence levels and recommended actions.

### 2. Hybrid Risk Analysis
- Natural Language Processing using TF-IDF.
- Machine Learning using a Gradient Boosting Classifier.
- Engineered fraud-related features.
- Severity-based rule and indicator evaluation.
- Hybrid scoring combining rule-based and ML signals.
- Explainable risk assessments rather than relying solely on black-box predictions.

The deterministic Risk Engine is the authoritative source of the final risk classification. The ML model provides supporting evidence and cannot override a Critical decision.

### 3. Automated Job Scanning
- Retrieve job listings from ten public job sources.
- Perform automated risk assessments on collected listings.
- Support manual scans and scheduled background scanning.
- Maintain scan history and job records.
- Avoid authenticated scraping and browser automation.

### 4. Risk Monitoring Dashboard
- View analysed job listings in one place.
- Group listings according to their risk levels.
- Filter jobs by risk, source, industry, role and location.
- Search job listings using keywords.
- View detailed job information and identified risk indicators.
- Monitor scanning activity and scan history.

### 5. CV-Based Job Matching
- Upload a CV in PDF, TXT or DOCX format, or paste CV text.
- Extract relevant skills, tools and job-role information.
- Compare CV content with collected job advertisements.
- Use TF-IDF and cosine similarity alongside skill and keyword matching.
- Generate job relevance scores and matched-term explanations.
- Keep job relevance scoring separate from security risk assessments.

### 6. Optional AI Explanation Enhancement
- Optional integration with OpenAI-compatible language model APIs.
- Improve the readability of risk explanations.
- Provide additional reasoning notes.
- Keep the deterministic Risk Engine responsible for final risk classifications.

## How It Works

The platform follows a hybrid analysis approach:

1. **Input Collection:** Accept job advertisement text or uploaded PDF and image files.
2. **Text Extraction:** Extract text from documents using document parsing and OCR.
3. **Text Processing:** Normalize and process extracted job advertisement content.
4. **Feature Extraction:** Generate TF-IDF features and engineered fraud-related indicators.
5. **Machine Learning:** Generate a supporting fraud probability using a Gradient Boosting Classifier.
6. **Risk Evaluation:** Evaluate severity-based indicators using the deterministic Risk Engine.
7. **Hybrid Scoring:** Combine rule-based and ML signals for additional scoring context.
8. **Result Generation:** Present an explainable risk classification, evidence and recommended actions.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML5, CSS3, JavaScript |
| Machine Learning | Scikit-learn, Gradient Boosting Classifier |
| NLP | TF-IDF, Text Processing |
| OCR & Document Processing | Tesseract OCR, Poppler, PDF Text Extraction |
| Data Storage | SQLite, PostgreSQL |
| Data Processing | Pandas, NumPy |
| Containerization | Docker |
| Deployment | Render |
| Testing | Pytest, Pytest-Cov |

## Architecture

The application is organised into modular components:

- **Risk Engine:** Evaluates risk indicators and determines the authoritative risk level.
- **ML Pipeline:** Processes job advertisement text and generates supporting predictions.
- **Scanner Module:** Collects listings from supported public job sources.
- **CV Matcher:** Evaluates the relevance of collected jobs against uploaded CVs.
- **Storage Layer:** Supports SQLite and PostgreSQL database backends.
- **Flask Application:** Provides application routes, API endpoints and dashboard functionality.
- **Frontend:** Provides the job analysis interface and monitoring dashboard.

## Installation and Setup

### Prerequisites

- Python
- pip
- Git
- Tesseract OCR and Poppler (required for image and scanned-PDF processing)

### 1. Clone the Repository

```bash
git clone https://github.com/SandunWick/Fake_job_detector.git
cd Fake_job_detector
```

### 2. Navigate to the Application

```bash
cd fakejob_app
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://localhost:5000
```

The job monitoring dashboard is available at:

```text
http://localhost:5000/dashboard
```

For complete setup instructions, environment variables, Docker configuration and deployment details, refer to the detailed application documentation in `fakejob_app/README.md`.

## Testing

Run the automated test suite:

```bash
python -m pytest
```

Run tests with coverage:

```bash
python -m pytest --cov --cov-report=term-missing
```

The project includes more than 390 automated tests and a configured coverage threshold.

## Important Notes and Limitations

- The machine learning model is a supporting component; the deterministic Risk Engine determines the final risk classification.
- The default model is trained using synthetic data. Real-world performance must be evaluated separately using the EMSCAD/Kaggle dataset.
- The system is primarily designed for English-language job advertisements.
- Risk assessments are screening recommendations, not definitive proof of fraud.
- Automated scanning uses supported public, unauthenticated job sources. LinkedIn listings can be analysed manually but are not automatically scraped.
- CV matching evaluates job relevance and does not predict hiring outcomes.

## Documentation

For detailed technical documentation, including:

- Model training and evaluation
- Risk indicators and scoring methodology
- API endpoints
- Automated scanning configuration
- CV matching implementation
- Environment variables
- Docker and Render deployment
- Security considerations

See [`fakejob_app/README.md`](fakejob_app/README.md).


---

*Scam Sentry is a job-risk screening tool designed to support safer and more informed job-search decisions.*
