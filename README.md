# Scam Message Detector (SMS / WhatsApp / Email)

An NLP classification project that detects whether a pasted SMS, WhatsApp message, or email is a **scam** or **genuine**, reports a **confidence score**, and highlights the **suspicious words and signals** that drove the prediction.

> **Why this project?** Scam messages—fake KYC updates, UPI cashback offers, lottery wins, and bogus courier alerts—target people constantly. Building an interpretable detector makes it genuinely useful to share with family members so they can double-check suspicious messages before clicking links.

---

## Example

**Input**
```text
Dear customer, your KYC is expired. Click http://bit.ly/xyz to update or your account will be blocked.
```

**Expected Output**
- **Prediction:** Scam (`96%` confidence)
- **Suspicious signals:** `"KYC"`, `"blocked"`, `"click"`, shortened URL (`bit.ly`)

---

## Project Roadmap & How It Works

1. **Data Collection** *(In Progress)*
   - Start with the **UCI SMS Spam Collection** dataset (`data/spam.csv`).
   - Augment it with real-world India-relevant scam examples (fake KYC notices, UPI cashback lures, lottery scams, and courier/delivery phishing) so the model generalizes beyond generic Western SMS spam.

2. **Text Cleaning & Preprocessing** *(Planned)*
   - Lowercase text, normalize/remove punctuation, handle URLs (e.g., flag shortened links) and numbers, and experiment with stopword removal (e.g., `"the"`, `"is"`) to measure how preprocessing choices affect performance.

3. **Feature Extraction (Text → Numbers)** *(Planned)*
   - Start with **Bag of Words (CountVectorizer)** as a baseline.
   - Move to **TF-IDF**, which upweights distinctive scam terms (like `"blocked"` or `"kyc"`) over common everyday words (like `"your"`).

4. **Model Training** *(Planned)*
   - Train baseline classifiers with `scikit-learn`:
     - **Multinomial Naive Bayes**
     - **Logistic Regression** (also helpful for inspecting feature weights to explain *why* a message was flagged)

5. **Proper Evaluation** *(Planned)*
   - Go beyond accuracy—since legitimate messages dominate real-world inboxes (e.g., 90% genuine means a dummy model predicting "genuine" gets 90% accuracy).
   - Focus on **Precision**, **Recall**, **F1-score**, and the **Confusion Matrix** to balance catching scams without drowning users in false alarms.

6. **Interactive Web App** *(Planned)*
   - Wrap the trained pipeline in a simple **Streamlit** app where anyone can paste a message and immediately see the verdict, confidence score, and influencing words.

7. **Stretch Goal: Transformer Comparison** *(Future)*
   - Fine-tune a compact transformer such as **DistilBERT** and benchmark it against the classical TF-IDF + Naive Bayes / Logistic Regression models to evaluate whether the extra complexity is worth it.

---

## Current Repository Structure

```text
nlp1/
├── data/
│   └── spam.csv              # UCI SMS Spam Collection dataset
├── notebook/
│   └── 01_explore.ipynb      # Initial dataset loading & exploration
├── src/                      # Preprocessing, model training, and Streamlit app (upcoming)
└── README.md
```

---

## Key Concepts Covered

- **Tokenization & Text Preprocessing**
- **Bag of Words & TF-IDF Vectorization**
- **Supervised Text Classification** (Naive Bayes & Logistic Regression)
- **Imbalanced Evaluation Metrics** (Precision, Recall, Confusion Matrix)
- **Model Interpretability** (surfacing top contributing tokens/signals)
- **App Deployment Basics** with Streamlit
- **Transfer Learning** with DistilBERT (stretch goal)

---

## Getting Started

1. **Activate the virtual environment** (Windows PowerShell):
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
2. **Explore the data** in [`notebook/01_explore.ipynb`](notebook/01_explore.ipynb) (`pandas` is used to load `data/spam.csv` with `latin-1` encoding and map `v1`/`v2` to `label`/`text`).
