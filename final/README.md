# Final presentation preparation

Open [final_presentation.ipynb](final_presentation.ipynb). It contains the complete analysis, saved outputs, a rubric checklist, a timed slide outline, and Q&A notes for **Predicting LLM Performance on Chess Puzzles using Public Data**.

The notebook uses the repository's saved Epoch/OpenRouter dataset. It compares Ridge, random forest, RBF SVR, and KNN over five seeds, keeps related model versions together in chronological splits, reports validation and test uncertainty, and provides two global importance methods plus an individual SHAP explanation. A validation-only comparison removes the AA indices. The later metadata snapshot limits claims about historical forecasting; the notebook explains this limitation.

## Open or rerun

The saved outputs can be read without rerunning. To recreate the environment, run from this directory:

```sh
conda env create -f environment.yml
conda activate data1030-final
python -m ipykernel install --user --name data1030-final --display-name "Python (DATA1030 final)"
jupyter lab final_presentation.ipynb
```

Select **Python (DATA1030 final)** and run all cells in order. The existing `data1030` environment was used to execute the delivered notebook. The version table, [environment.yml](environment.yml), and [installed_packages.txt](installed_packages.txt) record that environment. The full search performs 1,320 cross-validation fits plus refits; runtime depends on the machine. No API keys, network calls, or data refreshes are needed.

## Presentation material

- [Figures](../figures/final/): 12 charts, each in 300-dpi PNG and vector PDF.
- [Results](../results/final/): model grids, all CV candidates, five selected models, scores, predictions, importance tables, and data hashes.
- [Computed talking points](../results/final/presentation_findings.txt): actual results from the executed notebook.
- [Validation checks](../results/final/validation_checks.csv): execution checks, split isolation, and SHAP reconstruction.

The notebook's final sections give a 10-slide, 11-minute-40-second outline and backup-slide material. Fill the **exact presentation date** and **actual team contributions**; those details were not supplied. TA feedback must be reviewed separately. The first backup slide is the contribution template required by the supplied rubric.

The two PDFs supplied for preparation are identified by hash in [reference_documents.json](reference_documents.json). They are references, not runtime dependencies. The notebook includes linked prior-work sources and identifies its use of Codex assistance.

The notebook is in `final/` as requested. Generated figures and results follow the existing project layout. The rubric prefers source under `src/`; add a reviewed submission copy there if required. Save the eventual slide PDF in `report/`. The existing root README, original data, and midterm code were preserved. Nothing has been committed, pushed, published, or submitted.
