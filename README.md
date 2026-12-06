# BioEvidence AI: Evidence-Grounded Biomedical QA on a CPU

DATASCI 507 final project. All code is in one notebook, **`BioEvidence_AI.ipynb`**: a controlled
experiment on **PubMedQA PQA-L** (1,000 expert-labelled yes/no/maybe research questions) that
compares a TF-IDF baseline with zero-shot and fine-tuned FLAN-T5-Small, given no evidence, the
full abstract, or the two most question-similar sentences.

## Repository contents

| Path | Content |
|------|---------|
| `BioEvidence_AI.ipynb` | the complete pipeline: data audit, splits, leakage checks, six arms, fine-tuning, evaluation, figures, error analysis (saved with outputs) |
| `requirements.txt` | pinned package versions |
| `data/splits/*_pmids.txt` | frozen stratified 450/50/500 train/validation/test split (seed 42) |
| `outputs/predictions/test/*.csv` | per-record predictions for every arm on the 500 test questions |
| `outputs/training_history.json` | fine-tuning log (loss and validation macro-F1 per epoch) |
| `BioEvidence_AI_Final_Report.pdf` | final report (IEEE conference format) |
| `report/` | LaTeX source of the report (`BioEvidence_AI_Final_Report.tex`, self-contained) and its figures |

## Setup (Python 3.10–3.12, CPU only)

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install torch==2.15.0 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

## Run

Open `BioEvidence_AI.ipynb` from this folder in Jupyter or VS Code and run all cells, or run it
headless:

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 BioEvidence_AI.ipynb
```

Three settings in the first code cell control the run:

* `REUSE_SAVED_PREDICTIONS = True` (default) loads the saved predictions and recomputes all
  metrics, confidence intervals and figures in about a minute.
* `REUSE_SAVED_PREDICTIONS = False` recomputes every arm from scratch, including fine-tuning
  (about 2.5 hours on a laptop CPU).
* `SMOKE_TEST = True` runs the whole pipeline on a tiny subset in a few minutes.

The dataset and the `google/flan-t5-small` checkpoint download automatically on first use.

## Results (500 held-out test questions)

| Arm | Macro-F1 [95% CI] | Accuracy | Mean input tokens | Median latency (ms) |
|-----|-------------------|----------|-------------------|---------------------|
| B0 TF-IDF + LR | 0.400 [0.359, 0.447] | 0.574 | 219 | 4 |
| M1 zero-shot, question only | 0.168 [0.152, 0.181] | 0.338 | 71 | 231 |
| M2 zero-shot, full abstract | 0.339 [0.308, 0.366] | 0.542 | 380 | 1028 |
| M3 zero-shot, top-2 sentences | 0.344 [0.313, 0.373] | 0.548 | 140 | 372 |
| **M4 fine-tuned, full abstract** | **0.453** [0.411, 0.500] | **0.616** | 380 | 633 |
| M5 fine-tuned, top-2 sentences | 0.334 [0.296, 0.380] | 0.568 | 140 | 334 |

Research prototype only; not medical advice.
