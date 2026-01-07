# Copilot Instructions for AIML repository

This repository is a small collection of Jupyter notebooks with minimal, self-contained examples (numpy, pandas, matplotlib, seaborn). Use these instructions to be immediately productive when making changes or creating PRs.

## Quick summary (big picture)
- Primary artifacts: notebooks in the repo root: `ProbabilityFundamentals.ipynb`, `Example_1.ipynb`, `Eample_2.ipynb` (typo in filename), `Example_3.ipynb`.
- Purpose: educational/demo code showing basic numpy/pandas operations and small helper functions. There is no package structure, CI, or tests at the moment.

## How to run / reproduce locally
- Open the notebooks in VS Code (Notebook Editor) or Jupyterlab and run cells top-to-bottom to reproduce outputs.
- Typical dependencies used: numpy, pandas, matplotlib, seaborn. Example quick install:

```bash
pip install numpy pandas matplotlib seaborn
```

- Before committing changes to a notebook: run all cells and clear transient outputs if the change is purely code (keep outputs when adding examples is intentional).

## Project-specific conventions & patterns
- Notebooks are used as the canonical examples; small helper functions (e.g. `greet`, `calculate_rectangle_area`, `power` in `Example_3.ipynb`) are implemented inline as examples.
- Data is often created inline in the notebooks (small dicts, e.g., `Eample_2.ipynb` dataset). Do not introduce large external datasets without adding instructions and .gitignore entries.
- Typical missing-value handling pattern seen in `Example_1.ipynb` and `Eample_2.ipynb`: using `fillna(df['col'].mean(), inplace=True)` — follow this pattern where suitable.

## Common, high-value edits an AI agent can do
- Fix typos and small correctness issues (filename typo `Eample_2.ipynb` → `Example_2.ipynb`, import typos like a missing `i` in `import numpy as np`). These are low-risk, high-benefit edits.
- Extract small functions out of notebook cells and add unit tests (create `tests/test_<module>.py` and convert the logic to importable `.py` modules when sensible).
- Add a minimal `requirements.txt` listing the observed dependencies (use pinned or unpinned per collaborator preference) and a short `README.md` explaining how to run the notebooks.
- Add a `.gitignore` entry for `.ipynb_checkpoints/` and common Python artifacts if not present.

## Testing & CI notes (current state)
- There is no test framework or CI configured in the repo. If adding tests, prefer pytest and keep them small and deterministic.
- If proposing CI, use a single GitHub Actions workflow that installs dependencies and runs `pytest` and optionally runs notebook execution via `nbconvert` or `papermill` on one or two canonical notebooks.

## Editing notebooks guidance
- When modifying a notebook, run all cells to ensure no hidden state dependencies and save with clear, minimal outputs.
- Prefer adding new examples as additional cells rather than editing existing ones that contain unrelated demos.
- If converting notebook logic to a `.py` module for testing, keep the original notebook reference and add a short cell documenting the refactor.

## Commit & PR guidance for AI agents
- Keep commit messages short and explicit: `fix: typo in import in ProbabilityFundamentals.ipynb`, `chore: add requirements.txt`, `feat: add tests for example functions`.
- For non-trivial changes (refactors, adding CI), open a PR describing what tests were added and why the change is safe; include a short checklist of manual verification steps (e.g., "Run Example_3.ipynb to verify outputs").

## Safety and boundaries
- Do not add or commit large datasets or secrets. If a change requires external data, add reproducible generation code and instructions for obtaining data securely.
- Ask the maintainer (PR description + comment) before making broad structural changes (e.g., converting all notebooks to a package)—suggestions are fine, but get a review.

## Useful local examples (from repo)
- `ProbabilityFundamentals.ipynb`: computing column means with `np.mean(X, axis=0)` and printing results — small, ideal for quick fixes or unit-test extraction.
- `Example_3.ipynb`: contains small pure functions (`greet`, `calculate_rectangle_area`, `power`) that are ideal candidates for extraction into `src/` and unit tests.
- `Eample_2.ipynb`: demonstrates missing value handling and plotting (`seaborn.boxplot`) — useful to test plotting code and data preprocessing patterns.

---
If anything here is unclear or you want the file to emphasize a different workflow (e.g., strict pinning, specific CI), tell me which parts to adjust and I will update it.