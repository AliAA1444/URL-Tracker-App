# 🛡️ URL TRACKER (Beta)

### 🚀 Live Demo | تجربة الموقع
**[Click here to try the App](https://ali-url-tracker.streamlit.app/)**

---

## 📌 Overview
**URL TRACKER** is a phishing URL checker that combines a machine learning model with rule-based checks. It is tuned for **Saudi brands and services**. The model is a Random Forest trained at startup on **20,000 synthetic, balanced samples**.

## 🌟 Key Features
- **Synthetic training data:** 20,000 generated URLs, balanced (10k safe, 10k malicious).
- **Brand list:** typosquatting checks against **60 brand names** (about two thirds Saudi), including local banks (Alinma, AlRajhi, SNB), government portals (Absher, Nafath), and logistics companies (Aramex, SMSA).
- **Fuzzy matching:** uses Python's `difflib.SequenceMatcher` to flag domains that are very similar to a known brand name (similarity above 0.80).
- **Layered checks:** a whitelist of well-known domains, heuristic rules (entropy, sensitive keywords), and the model's prediction.

## 🛠️ Tech Stack
- **Language:** Python
- **Framework:** Streamlit
- **ML Library:** Scikit-Learn (Random Forest)
- **Data Logic:** Fuzzy Logic & Shannon Entropy for randomness detection.

---
*Developed by **Ali Alkhamees** - Computer Science Student (Artificial Intelligence specialization) at **Majmaah University**.*
