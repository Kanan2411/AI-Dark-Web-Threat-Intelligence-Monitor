# 🕸️ Dark Web Threat Intelligence Monitor

An AI/ML-powered Cyber Threat Detection Pipeline that classifies dark web forum content into threat categories like credential leaks, malware, and exploits.

---

## 🔍 About the Project

The dark web hosts a large volume of illicit activity — from selling stolen credentials to distributing malware and exploit kits. This project builds an end-to-end threat intelligence system that ingests raw text from dark web forums and automatically classifies it, scores risk, and generates alerts.

Two notebooks are included:
- **DTICYBER.ipynb** — A lightweight, beginner-friendly rule-based classifier
- **Dark_Web_Threat_Intelligence_Monitor_COMBINED.ipynb** — The full pipeline combining rule-based + advanced ML/DL models

---

## 🧠 Models & Techniques

| Approach | Method |
|----------|--------|
| Rule-Based | Keyword matching + risk scoring |
| Classical ML | Naive Bayes, Random Forest, XGBoost (TF-IDF features) |
| Deep Learning | LSTM / BiLSTM |
| Transformer | BERT (`bert-base-uncased`) |
| Explainability | SHAP, Captum |

---

## 📁 Repository Structure
├── Dark_Web_Threat_Intelligence_Monitor_AI/ML.ipynb
├── DTICYBER.ipynb
└── README.md

---

## ⚙️ Installation

```bash
pip install transformers torch scikit-learn xgboost shap captum pandas numpy matplotlib seaborn
```

Or just run in **Google Colab** — the notebooks handle installation automatically.

---

## ▶️ How to Run

1. Clone this repo or open directly in Colab
2. Start with `DTICYBER.ipynb` for a quick demo
3. Run `Dark_Web_Threat_Intelligence_Monitor_COMBINED.ipynb` for the full pipeline
4. Replace the sample dataset with your own CSV for real-world use

---

## 📊 Pipeline Overview

1. Load & label dark web text dataset
2. Rule-based classification & risk scoring
3. Alert generation & visualizations
4. Train Naive Bayes, Random Forest, XGBoost
5. Train LSTM / BiLSTM deep learning model
6. Fine-tune BERT transformer
7. Compare all models
8. Simulate live threat feed
9. Generate threat summary dashboard

---

## 🚀 Use Cases

- SOC (Security Operations Center) automation
- Dark web monitoring for brand/data protection
- Threat hunting and early warning systems
- Cybersecurity research and education

---

## ⚠️ Disclaimer

This project is intended for **educational and research purposes only**. Do not use it to access, scrape, or interact with illegal platforms or content.

---

## 🙋‍♂️ Author

Made with ❤️ for cybersecurity awareness and AI research.
