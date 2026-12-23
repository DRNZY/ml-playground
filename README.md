# ML playground

Learning ML from zero, in public. No accounts, no ads, no copy-paste learning.

## Run

```bash
cd ~/ml-playground
uv sync          # creates .venv from pyproject.toml (first time only)
uv run jupyter lab
```

**Interactive lab (no install, works offline):** open `interactive/index.html` in a browser.
Three experiments with missions, tied to the notebooks: gradient descent (learning-rate explosion), threshold & costs (FN vs FP trade-off), overfitting (degree 1–9, train vs test error).

## Rules — non-negotiable

1. **25-minute blocks.** One block = one numbered section. Stop at the timer, note where you stopped.
2. **DO, then SAY ALOUD.** Run it, then explain it out loud in your own words. Cannot say it = not learned.
3. **Retype, never paste solutions.** AI shows code → you type it from scratch → you explain every line.
4. **Check cell must say ✓** before you move to the next section. "Not yet" = fix, rerun.
5. **Red error = information.** Read only the last line, fix that one thing, rerun.

## Order — do not skip

| Step | File | You learn | Done when |
|---|---|---|---|
| 00 | `00-start-here/00_first_steps.ipynb` | variables, loops, functions, NumPy, pandas, first plot | every check cell ✓ |
| 00b | `00-start-here/01_data_basics.ipynb` | real table: filter, groupby, histogram per class, train/test split | every check cell ✓ + explain-aloud passed |
| 01 | `01-first-model/first_model.ipynb` | framing → EDA → baseline → models → error analysis, end-to-end | conclusion filled in, explain-aloud passed |

## After 01 — homework queue (unchanged plan)

- [ ] **Step 1 (ongoing):** stats/probability refresh (StatQuest + coursework).
- [ ] **Step 3 (wks 10–16):** second project, different shape — California housing regression via `fetch_california_housing`, or Kairos trade-journal features with strict leakage discipline.
- [ ] **Step 4 (from wk 6):** weekly closed-book timed Python/stats drills (HackerRank easy/medium).

## Environment

- Python 3.13 via `uv` (see `pyproject.toml` / `uv.lock`).
- Dataset for 00b/01 is built into scikit-learn (`load_breast_cancer`) — no downloads, works offline.
