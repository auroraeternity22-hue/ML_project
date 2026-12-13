# Effects of Missing Data and Missingness Indicators on Group Outcomes in Income Prediction

DS4023 Machine Learning course project, Group 9, Fall 2026.

We predict whether a person's annual income exceeds $50,000 using the 2018 American Community Survey (ACS) 1-Year PUMS person records for Georgia. We study how masking weekly work hours (`WKHP`) changes overall ROC-AUC and group-level false negative and false positive rates. We compare median imputation (M1) with median imputation plus a missingness indicator (M2), using logistic regression as the primary model and random forest as a supplementary comparison.

## Download the code

[Download DS4023_Code.zip](https://github.com/auroraeternity22-hue/ML_project/releases/latest/download/DS4023_Code.zip) from the latest [GitHub Release](https://github.com/auroraeternity22-hue/ML_project/releases).

Extract the complete archive and run the commands below from the extracted `DS4023_Code/` folder, which contains `Data/`, `evaluation/`, `model/`, and `data_guide.md`. Keep the directory structure intact so the scripts can locate their inputs.

## Reproduce the evaluation and figures

Use Python 3.13.1 with pandas 3.0.3 and NumPy 2.2.2. The English figure workflow uses MATLAB R2026a Update 5 and Arial.

```bash
python -m pip install pandas==3.0.3 numpy==2.2.2
python evaluation/run_evaluation.py --clean-derived
matlab -batch "addpath('evaluation'); make_figures('en')"
```

The evaluation script reads the archived experiment results and rebuilds the tables in `evaluation/tables/`. MATLAB builds the English figures in `evaluation/matlab_figures/en/` using the archived results and the bundled Experiment C prediction scores.

## Optional data preparation and retraining

The archive includes the raw Census files and the prepared splits and masks. To rebuild the data inputs, use the documented Windows and Python 3.12 environment and run these commands in order.

```bash
python Data/check_data.py
python Data/split_data.py
python Data/make_missing_data.py
```

To retrain the models on the included data, use Python 3.12.10 in a separate environment.

```bash
python -m pip install pandas==2.3.3 numpy==2.0.2 scikit-learn==1.6.1 scipy==1.15.3
python model/train_models.py
```

Training writes its results to `model/results/`. See the README and `data_guide.md` inside the archive for details on the data, experiment design, and optional score export.

## Data source

The U.S. Census Bureau's 2018 ACS 1-Year PUMS files provide the raw Georgia person records. The project uses the Folktables ACSIncome task to define the prediction label and cohort. [Download the Census dataset](https://www2.census.gov/programs-surveys/acs/data/pums/2018/1-Year/csv_pga.zip) · [Folktables ACSIncome documentation](https://github.com/socialfoundations/folktables)
