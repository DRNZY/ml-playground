# ML playground

Learning ML from zero, in public: notebooks, exercises, and the plan. No accounts, no ads.

## Run

```bash
cd ~/ml-playground
uv run jupyter lab
```

## Plan

- [ ] **Step -1 (start here):** `00-start-here/00_first_steps.ipynb` — bare beginning: cells, variables, lists, functions, NumPy, pandas, first plot. Assumes zero Python.

- [ ] **Step 0 (wks 1-3):** Python-for-data fluency in notebooks (pandas/NumPy/plots).
  Rule: AI generates -> retype from scratch -> explain aloud.
- [ ] **Step 1 (ongoing):** Stats/probability refresh (StatQuest + coursework).
- [ ] **Step 2 (wks 4-10):** `01-first-model/first_model.ipynb` end-to-end (framing, EDA,
  baseline, CV, metrics, error analysis, write-up).
- [ ] **Step 3 (wks 10-16):** Second project, different shape (time series or regression;
  candidate: California housing via `fetch_california_housing`, or Kairos trade-journal
  features with strict leakage discipline).
- [ ] **Step 4 (from wk 6):** Weekly closed-book timed Python/stats drills (HackerRank easy/medium).

## Environment

- .venv: jupyterlab, pandas, scikit-learn, matplotlib (via uv)
- Dataset for project 1 is built into scikit-learn (`load_breast_cancer`) — no downloads needed.
