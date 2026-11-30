# Pulmonary embolism segmentation on five FUMPE scans
Andrew Yang. This project compares threshold, local and regularized segmentation on PAT001–PAT005. The threshold method had the highest mean Dice (0.00835), followed by local updates (0.00700) and regularization (0.00632).

## Contents
Original notebook and its saved outputs are in notebooks/. Standalone solver and evaluation code extracted from the notebook are in src/. Results contain three reference figures, five-patient means, paired Dice comparisons, and PAT002 counts. Prompt files are summaries. The submitted paper lives at report/final-report.pdf in the existing GitHub repository.

## Data
Download the five cases and annotations from FUMPE (https://doi.org/10.6084/m9.figshare.c.4107803). Keep source archives, DICOM series and prepared NIfTI masks locally in data/raw/ and data/processed/. The repository tracks the directory structure. The notebook demonstrates mask conversion and slice-order verification for PAT001. Prepare and verify an aligned mask for each patient before running the evaluator.

## Run from the repository root
Use Python 3 and a C++17 compiler. Create and activate a virtual environment, then run:

```sh
python -m pip install -r requirements.txt
c++ -std=c++17 -O3 src/solver.cpp -o src/solver
python src/smoke.py
```

Create data/processed/manifest.csv with columns patient,dataset,image,mask and one row per patient. Paths are relative to the manifest unless absolute. For example, a first row might be PAT001,FUMPE,../raw/PAT001,PAT001_clot.nii.gz. The image path must contain one DICOM series and the mask must match the scan grid. Add PAT002 through PAT005 with their own paths. Then run:

```sh
python src/experiment.py data/processed/manifest.csv results/runs/run-01
```

Use a fresh output directory for each run. The evaluator writes patient scores, comparison and fold CSVs, and predicted masks. Match predictions using patients.csv because output filenames use shuffled indices. The notebook preserves the original Colab paths and setup commands; use the standalone entry point above for local runs. The saved aggregate output does not include individual patient score rows. The deep learning script is optional and was outside the reported comparison.
