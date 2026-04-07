# 🔵 SAP S/4HANA Cloud Scope Identifier

**AI-powered scope matching for SAP S/4HANA Cloud 2602 (US) — 100% local, free, community-powered.**

Upload your As-Is business process document. The AI analyzes it as an SAP Solution Architect and identifies all relevant SAP S/4HANA Cloud Best Practice scope items — with confidence scores, justifications, and a self-learning feedback loop that gets smarter with every correction from every user.

---

## ✨ Features

- **🧠 Local AI** — runs Llama 3.1 8B via Ollama on your Mac, no API key needed
- **🎯 635 scope items** from SAP S/4HANA Cloud Best Practices 2602 (US)
- **🌐 Community learning** — corrections from all users are shared back to improve everyone's model
- **📚 Self-learning** — teach the model missed scope IDs; it applies them to all future analyses
- **🔍 Semantic matching** — understands business intent, not just keywords
- **📥 Export** — download results as CSV or JSON

---

## 🚀 Quick Start (Mac)

**Option 1 — One-click setup:**
```bash
# Download or clone this repo, then:
bash setup_and_run.sh
```
The script installs everything and launches the app automatically.

**Option 2 — Manual:**
```bash
# 1. Install Ollama
brew install ollama

# 2. Download the AI model (one-time, ~5GB)
ollama pull llama3.1:8b

# 3. Start Ollama (keep this tab open)
ollama serve

# 4. In a new tab — install Python packages
python3 -m venv ~/sap_matcher_env
source ~/sap_matcher_env/bin/activate
pip install -r requirements.txt

# 5. Launch the app
streamlit run SAP_Scope_Matcher_AI.py
```

Open your browser to **http://localhost:8501**

---

## 📋 Requirements

| | |
|---|---|
| **OS** | macOS (Apple Silicon or Intel) |
| **RAM** | 16 GB recommended (8 GB minimum) |
| **Disk** | ~8 GB free (model + packages) |
| **Python** | 3.10 or later |
| **Internet** | First-time setup only |

---

## 🌐 Community Learning

This app has a built-in feedback loop that benefits everyone:

1. After each analysis, scroll to **🧠 Teach the Model**
2. Select any scope IDs the model missed and add a reason
3. Save locally — immediately improves **your** future analyses
4. Click **Share with Community** → opens a GitHub Issue pre-filled with your corrections
5. Corrections are reviewed and merged into `community_examples.json`
6. All users automatically receive your improvements on their next run

**The more people contribute, the smarter the model gets for everyone.**

### How to contribute corrections

1. Run an analysis and identify missed scope IDs
2. Click **"Open GitHub Issue to Contribute"** in the app
3. Paste your corrections JSON into the issue
4. We'll review and merge within 48 hours

---

## 📁 Files

| File | Description |
|------|-------------|
| `SAP_Scope_Matcher_AI.py` | Main Streamlit app |
| `bm25_index.json` | Pre-computed BM25 index of 635 SAP scope items |
| `community_examples.json` | Shared learned examples from all users |
| `requirements.txt` | Python dependencies |
| `setup_and_run.sh` | One-click setup & launch script |
| `learned_examples.json` | Your local corrections (auto-created, not synced) |

---

## 🔧 How It Works

```
As-Is Document
      │
      ▼
  BM25 Pre-filter ──── 100 best candidates from 635 scope items
      │
      ▼
  Llama 3.1 8B ──── reads your full document + candidates
  (SAP Solution       + community & local learned examples
   Architect mode)
      │
      ▼
  Ranked Scope IDs with:
  • Tier (HIGH / MEDIUM / LOW)
  • Confidence score
  • As-Is → SAP capability mapping
  • Justification referencing your document
```

---

## 📊 SAP Coverage

- **Release:** SAP S/4HANA Cloud Public Edition 2602
- **Region:** US
- **Scope items:** 635
- **Source:** SAP Best Practice documents (Test Scripts + Setup Guides)

---

## 🤝 Contributing

- **Corrections:** Use the in-app **🧠 Teach the Model** feature and submit a GitHub Issue
- **Bug reports:** Open an issue with the error details
- **Improvements:** Pull requests welcome

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

*Built with ❤️ for the SAP community*
