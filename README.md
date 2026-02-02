# 📊 CaseInsights AI: Predictive Case Management & Automated Analytics

**CaseInsights AI** is a full-stack solution that combines predictive modeling, real-time API deployment, and AI-powered business insights. It predicts whether a case will be **Resolved** or **Not Resolved** and generates analytics-based summaries for decision-making.

---

## Overview

CaseInsights AI integrates three layers:

1. **Predictive Layer (Python)**

   * Decision Tree model predicts case outcomes based on `age`, `risk_score`, `years_exp`, `workload`, and `priority`.
   * Model trained on historical case, client, and staff data.

2. **Deployment Layer (FastAPI)**

   * Exposes `/predict` endpoint for real-time predictions.
   * Returns `status` (`Resolved` / `Not Resolved`) and confidence score.

3. **Insights Layer**

   * `CaseInsightsAgent` computes:

     * Most common case types
     * Key risk factors influencing resolution
     * Staff performance (resolution rates)
     * Escalation patterns by client age
   * Integrates with **Ollama LLM** to generate business-friendly summaries of trends, implications, and risks.

---

## Technical Stack

| Layer             | Technology                |
| ----------------- | ------------------------- |
| Model Training    | Python 3.9, Scikit-Learn  |
| Model Persistence | Joblib (`case_model.pkl`) |
| API Server        | FastAPI                   |
| AI Summarization  | Ollama LLM (`gemma3:1b`)  |
| Data Analysis     | Pandas, NumPy             |
| Deployment        | Docker-ready (optional)   |

---

## Model Training

* Features: `age`, `risk_score`, `years_exp`, `workload`, `priority`
* Target: `is_resolved` (1 = Resolved, 0 = Not Resolved)
* Train/Test Split: 80/20
* Algorithm: Decision Tree Classifier (max_depth=3)
* Model saved with Joblib for reuse in FastAPI

### Evaluation Metrics

```
# Example output (confusion matrix & classification report)
Confusion Matrix:
[[TN, FP],
 [FN, TP]]

Classification Report:
Precision | Recall | F1-Score
```

---

## API Usage

### Predict Endpoint

**POST `/predict`**

**Request Body:**

```json
{
  "age": 35,
  "risk_score": 0.7,
  "years_exp": 5,
  "workload": 10,
  "priority": 2
}
```

**Response:**

```json
{
  "status": "Resolved",
  "confidence_score": 0.78
}
```

### Example FastAPI Inference

```python
features = [[age, risk_score, years_exp, workload, priority]]
prediction = model.predict(features)
probability = model.predict_proba(features)
```

---

## Insights & Analysis

`CaseInsightsAgent` provides:

* Most common case types (by priority)
* Resolution rates per staff member
* Correlation between risk score and resolution
* Escalation patterns by client age

Integration with Ollama LLM generates **concise business summaries**, e.g.:

* Key trends
* Business implications
* Risks or limitations

---

## Getting Started

### Prerequisites

* Python 3.9+
* FastAPI (`pip install fastapi uvicorn`)
* Joblib, Pandas, NumPy, Scikit-Learn
* `case_model.pkl` (trained Decision Tree model)
* Ollama LLM for insights (optional)

### Installation & Run

```bash
# Install dependencies
pip install -r requirements.txt

# Start FastAPI server
uvicorn main:app --reload
```

---

## Future Enhancements

* Expand model to multi-class prediction (Resolved, Escalated, Pending)
* Real-time dashboards for staff and case performance
* Automated alerts for high-risk cases
* Multi-user API with authentication and role-based access
* Containerized deployment with Docker

---

## Project Significance

**CaseInsights AI** demonstrates a complete **predictive case management workflow**:

* Combines Python modeling, API deployment, and AI-generated business insights
* Provides actionable analytics for operations, staffing, and risk management
* Ideal for enterprises seeking **data-driven decision-making** and **AI-assisted case resolution**
