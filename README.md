# DS 3000 Final Project: Who Gets Studied?

Violet Fiorella and Joy Lee

For our DS 3000 project we looked at clinical trials on ClinicalTrials.gov for four female-specific conditions (endometriosis, PMOS, uterine fibroids, menopause) and four male-specific conditions (benign prostatic hyperplasia, erectile dysfunction, male hypogonadism, Peyronie's disease). We wanted to see if female-specific trials are smaller, shorter or longer, less funded by industry, or more likely to end early.

## What's in here

* `FiorellaLee.DS3000.ProjectPhaseII.ipynb` gets the trial data from the ClinicalTrials.gov API, cleans it, and saves it as `clinical_trials_clean.csv`.
* `clinical_trials_clean.csv` is the cleaned data we used for everything in the report (6,218 trials). ClinicalTrials.gov updates every day, so if you rerun the Phase II notebook the counts will be a little different.
* `FiorellaLee.DS3000.FinalProject.ipynb` has our two models. The first is a linear regression we coded ourselves in NumPy, and the second is a random forest from scikit-learn.
* `figures/` has the two figures from the report, one for each model.
* `results/` has the tables the final notebook saves, like the regression coefficients and the random forest scores for each group.
* `requirements.txt` lists the Python packages we used.

## How to run it

Install the packages with `pip install -r requirements.txt`, then open `FiorellaLee.DS3000.FinalProject.ipynb` with the CSV in the same folder and run all the cells. It takes about two minutes and saves new copies of everything in `figures/` and `results/`.
