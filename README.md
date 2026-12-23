# Predicting 30-Day Hospital Readmission Among Patients With Diabetes

**Kirti Sharma | Springboard Data Science Career Track | Capstone Two**

Can information available at discharge help identify encounters likely to be followed by early readmission?

## Highlights

- **99,343 eligible encounters** from a historical dataset covering 130 U.S. hospitals (1999–2008).
- **11.39%** early-readmission prevalence in the eligible cohort.
- **26.4% vs. 8.6%** observed readmission rates for encounters with three or more prior inpatient visits versus none.
- **LightGBM:** held-out test AP 0.227 (baseline 0.112); ROC-AUC 0.669; precision 19.1%; recall 50.4%.
- **Interpretation:** a useful exploratory ranking signal with substantial false positives and missed readmissions. Not validated for clinical deployment.

![Prior inpatient visits and readmission](figures/prior_inpatient_readmission.png)

## Submission — Unit 18.4

| Deliverable | File |
|---|---|
| Final project report | [PDF](Capstone_Final_Project_Report.pdf) · [Markdown](Capstone_Final_Project_Report.md) |
| Model metrics and actual/predicted counts | [Capstone_Final_Model_Metrics.csv](Capstone_Final_Model_Metrics.csv) |
| Final presentation | [Capstone_Final_Presentation.pptx](Capstone_Final_Presentation.pptx) |
| Mentor presentation notes | [Capstone_Final_Presentation_Speaker_Notes.md](Capstone_Final_Presentation_Speaker_Notes.md) |

## Project workflow

1. [Data wrangling HTML export](Capstone_Two_Data_Wrangling.html) documents earlier cleaning. Use the original wrangling notebook from your existing repository if available.
2. [EDA](Capstone_Two_EDA_Diabetes_Readmission_Kirti.ipynb) explores the target and candidate features.
3. [Preprocessing and training data development](Capstone_Two_Preprocessing_Training_Data_Kirti.ipynb) defines the eligible cohort and patient-grouped train/validation/test splits.
4. [Modeling](Capstone_Two_Modeling_Kirti.ipynb) compares a baseline, Logistic Regression, Random Forest and LightGBM using grouped cross-validation and held-out validation/test evaluation.
5. [Data storytelling](Craft_a_Story_from_a_Dataset_KS_12202026.ipynb) presents prior inpatient utilization and early-readmission patterns.
6. Aggregate modeling results are in `model_artifacts/`. Visuals are in `figures/`.

## Reproducing the analysis

- Work from the repository root, where `diabetes_readmission_clean.csv` is located.
- Create a Python environment and install dependencies: `python -m pip install -r requirements.txt`.
- Start Jupyter Lab or Notebook (e.g., `jupyter lab`).
- Run EDA, preprocessing, then modeling using Restart Kernel / Run All; finally run the storytelling notebook. The optional raw-data check in EDA runs only if the UCI `diabetic_data.csv` file is placed in the root.
- The original modeling notebook regenerates `preprocessed_data/` (if preprocessing is run) and `model_artifacts/`; those directories contain generated files. The supplied aggregate metrics preserve the original completed run. The final report's headline values correspond to those saved outputs.
- The original notebook execution used scikit-learn 1.8.0 and LightGBM 4.7.0. Exact results can vary across versions/platforms; confirm package compatibility. The documentation pass checked saved output errors, Python syntax, cohort totals, patient split and confusion-matrix metrics, but did not rerun model fitting.

## Data source and responsible use

[Diabetes 130-US Hospitals for Years 1999–2008, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008). The supplied cleaned file derives from the public historical dataset and retains original dataset identifiers for patient grouping. Confirm dataset sharing terms before publishing; never include any non-public work or real clinical records. Generated individual label files and model binaries are not needed in GitHub; the `.gitignore` excludes them.

This educational project is not a clinical intervention or validated individual risk assessment. Further external/temporal validation, calibration, fairness review and stakeholder input are required.

