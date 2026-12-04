# Lithium-ion battery state-of-health estimation (ENEL 525 course project)

Muskan Fatima and Stuti Garg, University of Calgary, Fall 2026.

This project estimates a lithium-ion cell's state of health (SOH) from the first five minutes of a discharge, using voltage, temperature and cycle-count features. A cycle-count linear regression baseline is compared with Ridge regression and a random forest. Every model is evaluated with nested leave-one-battery-out cross-validation, so all reported errors are on batteries the model never saw during training or tuning. Extension experiments test shorter measurement windows, fewer sensors, gradient boosting and a hybrid trend-plus-forest model.

## Files

| File | Contents |
| --- | --- |
| `ENEL525_Battery_SOH.ipynb` | The complete analysis, from data download to all results and figures |
| `requirements.txt` | Python packages and the versions used |
| `README.md` | This file |

## Data

NASA Ames Prognostics Center of Excellence, *Battery Data Set* (B. Saha and K. Goebel, 2007), FY08Q4 subset: cells B0005, B0006, B0007 and B0018. The data is public and contains no personal information.

The notebook downloads the archive automatically (about 210 MB) into a `data/` folder next to the notebook. If the download fails, get the "Battery Data Set" archive from the NASA Prognostics Data Repository by hand and either

- save the zip file as `data/nasa_battery_data.zip`, or
- put `B0005.mat`, `B0006.mat`, `B0007.mat` and `B0018.mat` directly in `data/`.

The notebook checks the files' contents (operation counts and first measured capacities) before any modelling starts.

## Running it

**Google Colab:** upload the notebook and choose Runtime > Run all. Colab already has the required packages; if its scikit-learn or pandas version differs from `requirements.txt`, run `!pip install -r requirements.txt` first and restart the runtime.

**Locally:**

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook ENEL525_Battery_SOH.ipynb
```

Then run all cells from top to bottom. A full run takes about 10 minutes on a standard CPU.

## Reproducibility

- Random seeds: the random forest, gradient boosting and hybrid models use `random_state=525`. Linear and Ridge regression are deterministic.
- The last cell prints the library versions actually loaded and checks that every model was scored on the same 632 rows.
- Headline results (mean over the four held-out batteries): baseline RMSE 5.91, Ridge 3.94, random forest 2.61 SOH percentage points.

## AI assistance

An AI assistant (Claude, by Anthropic) helped write and explain parts of the code and report. The team ran all code, checked all results and is responsible for the submission.
