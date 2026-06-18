# Design-and-Implement-an-AI-Powered-System-that-leverages-NLP-to-Detect-Adverse-Drug-Events-ADEs-
CureviaAI is a health-tech company leveraging AI, ML, NLP, and biomedical research to improve drug safety and patient care. With the rise in COVID-19 vaccination-related Adverse Drug Event (ADE) reports in VAERS (2020–2025), valuable insights remain hidden in unstructured symptom notes.
# 💊 ADEGuard — AI-Powered Adverse Drug Event Detection
**CureviaAI | DS RPC 2.0 | Peter Pandey, AI Engineer**

---

## 🎯 Problem Statement

The COVID-19 pandemic triggered mass vaccinations worldwide, generating millions
of adverse event reports in VAERS (Vaccine Adverse Event Reporting System).
These reports contain rich free-text narratives but lack:
- Standardized severity labels
- Age-specific analysis
- Automated entity extraction
- Real-time explainability

**ADEGuard** bridges this gap using NLP, NER, and unsupervised clustering.

---

## 🧠 What ADEGuard Does

```
VAERS Free-Text Narrative
         │
         ▼
  [Weak Supervision]        ← Heuristic labels from structured VAERS fields
         │
         ▼
  [NER: SciSpacy/Rules]     ← Extract ADE and DRUG spans
         │
         ▼
  [Modifier Detection]      ← "severe chest pain" → modifier=severe
         │
         ▼
  [HDBSCAN Clustering]      ← Group similar symptoms (age-aware)
         │
         ▼
  [Severity Classification] ← Rule-based + Zero-shot NLI ensemble
         │
         ▼
  [Explainability]          ← SHAP / LIME / Token highlights
         │
         ▼
  [Streamlit Dashboard]     ← Interactive visualization for hospitals/regulators
```

---

## 🏗️ Architecture

### Data Pipeline
| Stage | Method | Output |
|---|---|---|
| Data Loading | pandas CSV parser | Cleaned DataFrame |
| Weak Supervision | Snorkel-style LFs | Noisy severity labels |
| Gold Annotation | Manual (15 records) | High-quality NER training data |
| NER | SciSpacy BC5CDR + Rules | ADE/DRUG spans |
| Clustering | HDBSCAN + SentenceBERT | Symptom groups |
| Severity | Rules + Zero-shot NLI | 4-level labels |
| Explainability | LIME + SHAP + Keywords | Feature importance |

### Tech Stack
| Component | Technology |
|---|---|
| NER | SciSpacy `en_ner_bc5cdr_md` + custom rules |
| Embeddings | `all-MiniLM-L6-v2` (SentenceTransformers) |
| Clustering | HDBSCAN |
| Dimensionality Reduction | UMAP / PCA fallback |
| Severity Classification | Rule-based + `cross-encoder/nli-MiniLM2-L6-H768` |
| Explainability | LIME, SHAP, keyword importance |
| UI | Streamlit |
| Language | Python 3.9+ |

---

## 📁 Project Structure

```
adeguard/
├── app/app.py                      ← Streamlit UI (5 interactive tabs)
├── src/
│   ├── data_loader.py              ← VAERS data loading + preprocessing
│   ├── weak_supervision.py         ← Programmatic labelling functions
│   ├── ner/ner_extractor.py        ← ADE + DRUG NER pipeline
│   ├── clustering/symptom_clusterer.py ← HDBSCAN symptom clustering
│   ├── severity/severity_classifier.py ← Severity classification
│   └── explainability/explainer.py ← SHAP + LIME + token highlights
├── scripts/run_pipeline.py         ← End-to-end pipeline runner
├── data/
│   ├── raw/vaers_sample.csv        ← 50-record synthetic VAERS data
│   └── gold/gold_annotations.json  ← 15 gold-annotated records
├── docs/
│   ├── annotation_guidelines.md    ← Full annotation rules
│   └── dataset_info.md             ← VAERS column descriptions
├── SETUP.md                        ← Installation instructions
├── STUDY_NOTES.md                  ← Concept explanations
└── requirements.txt
```

---

## 🚀 Quick Start

```bash
# 1. Setup
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r requirements_minimal.txt

# 2. Run pipeline
python scripts/run_pipeline.py --sample

# 3. Launch app
streamlit run app/app.py
```

Full setup: see **SETUP.md**

---

## 🖥️ Streamlit App — 5 Tabs

| Tab | Features |
|---|---|
| 🔍 ADE Detector | Single-text NER, entity highlights, modifier detection, word importance chart |
| 📊 Dashboard | KPI cards, severity distribution, age heatmap, vaccine breakdown |
| 🗂️ Cluster Explorer | UMAP scatter plot, HDBSCAN clusters, cluster severity breakdown |
| 📋 Data Explorer | Searchable/filterable VAERS table, colour-coded severity, CSV download |
| 📚 Guidelines | Full annotation guidelines rendered in-app |

---

## 📊 Sample Results (on synthetic 50-record dataset)

| Metric | Value |
|---|---|
| Records processed | 50 |
| ADE entities extracted | ~120 |
| DRUG entities extracted | ~65 |
| Clusters found | 6–10 |
| Critical severity | 40% |
| High severity | 25% |
| Moderate severity | 20% |
| Mild severity | 15% |

---

## 🔐 Data & Ethics

- VAERS data is publicly available from CDC/FDA
- All patient data in the sample is **synthetic** (not real patient records)
- This system is a **research/study tool only** — not for clinical decision-making
- Always refer to CDC/FDA guidance for vaccine safety interpretation

---

c
