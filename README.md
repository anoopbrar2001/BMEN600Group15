# BMEN600 Project
## Team 15
## Introduction
This Github repository contains both our midterm and final code, outputs, and figures. Additionally, this README file contains our process for narrowing down our topic, choosing our dataset, and information about the repository contents as well as how to run both of the Jupyter Notebooks we created. 
## Team Members
Anoop Brar, Ella Marie Watson, Noah Willfong, Aashir Ali
## Candidate Project 1
## Biomedical Problem
Wearable Sensors for Seizure Detection
## Possible Research Question:
Is there a way to develop a wearable sensor that utilizes non EEG & ECG data for early seizure prediction in pediatric epileptic patients?
## Data set
https://openneuro.org/datasets/ds005873/versions/1.1.0
## Biggest Uncertainty:
Our biggest uncertainty is the size of the dataset and if it will provide sufficient and relevant data for the project.
## Candidate Project 2
Impaired Gait Analysis for Rehabilitation of Concussion Patients
## Possible Research Question
Can gait analysis be used for rehabilitation for adult patients with traumatic brain injuries?
## Data set
https://zenodo.org/records/15729056
## Biggest Uncertainty:
Our biggest uncertainty is the need for multiple datasets to do a proper comparison of impaired & non-impaired patients.
## Current decision:
We are currently leaning towards Project 1, due to the availability of data related to seizure prediction, symptoms, and the variety of tracking methods (EEG, ECG, etc.)
## Project Decision
REVISE - The overall project works, but we need to assess the feasibility of our target population, what specific physiological data makes the most sense for us to measure, and the research gap our project fills.
## REVISED RESEARCH QUESTION
How accurately can non-convulsive focal seizures be detected from accelerometer, gyroscope and EMG technology? 
## Team plan

<img width="970" height="745" alt="image" src="https://github.com/user-attachments/assets/bb5f1824-e98f-4dfe-9162-229e7e270d3f" />

## Participant metadata table:
The participant-level metadata and recording summary are available below:

- [View participant metadata and recording summary](data/output/02_participant_metadata_full_cleaned_for_audit.csv)

## Dataset source and access
The project uses the SeizeIT2 dataset, available through OpenNeuro, ds005873, version 1.1.0. The dataset contains physiological recordings, including movement and EMG data, that will be investigated for non-convulsive focal seizure detection. The dataset can be found at: https://openneuro.org/datasets/ds005873/versions/1.1.0
The raw dataset is accessed from the original source and is not duplicated in this repository. The repository contains our analysis code and derived metadata outputs. Dataset access and use should follow the terms specified by the original source.

## Midterm Progress Update
We have developed a preliminary metadata analysis to summarize participant characteristics, identify available signal files, and compare dataset counts with figures used in our project report. The current outputs provide an initial assessment of data availability but do not establish seizure-detection accuracy. Event annotation validation, confirmation of sensor channels, and model evaluation remain outstanding.

## Midterm Repository Contents
## Notebook

SeizeIT2_Simple_Midterm_Notebook.ipynb: Jupyter Notebook containing the preliminary metadata analysis, file inventory, and dataset consistency checks.

## Raw and Initial Data (/data/output)

01_participants_uncleaned.tsv: Original participant metadata retrieved for the analysis.

01_file_inventory_uncleaned.csv: Initial inventory of files identified in the dataset.

01_event_annotations_uncleaned.csv: Initial event annotation output.

01_event_download_errors.csv: Log of errors encountered during event annotation retrieval.

## Cleaned Data and Analysis Tables (/data/output)

02_participants_cleaned.tsv: Cleaned participant metadata.

02_file_inventory_cleaned.csv: Cleaned dataset file inventory.

02_event_annotations_cleaned.csv: Processed event annotation output.

02_participant_analysis_table_cleaned.csv: Participant-level analysis table containing participant information and sensor availability indicators.

02_participant_metadata_full_cleaned_for_audit.csv: Detailed cleaned participant metadata retained for auditing.

## Summary and Validation Outputs (/data/output)

03_report_consistency_check.csv: Compares calculated dataset counts with figures used in the project report.

04_preliminary_dataset_summary.csv: Summarizes preliminary dataset statistics, including participant counts and sensor file availability.

## Software & Setup
The preliminary analysis uses Python in Jupyter Notebook. The main packages include pandas and NumPy, alongside Python's standard libraries for retrieving dataset metadata.
Install the required packages using:
pip install pandas numpy ipython jupyter

## How to Run the Preliminary Analysis
1. Clone or download this repository.
2. Install the required Python packages.
3. Open Jupyter Notebook in the project directory.
4. Open SeizeIT2_Simple_Midterm_Notebook.ipynb.
5. Run the notebook cells in order.
6. Review the generated CSV files in the output directory.
An internet connection is required to retrieve metadata from the configured dataset sources.

## Limitations
The current analysis summarizes file availability rather than usable seizure events. The number of eligible non-convulsive focal seizures has not yet been established, and the required accelerometer, gyroscope, and EMG channels must be verified. Dataset version consistency must also be checked before the final analysis.

## Final Repository Contents
# Final Project

## Final Research Question
How accurately can non-convulsive focal seizures be detected from accelerometer (ACC), gyroscope (GYR) and electromyography (EMG) data, and does adding GYR and EMG improve detection beyond ACC alone?

## Final Repository Contents

### Notebook (`/final`)

`BMEN600_Project_finalnotebook.ipynb`: the complete final analysis, designed to run on Google Colab. It has two parts:

- **Part A: Participant-level metadata summary.** Downloads only the small metadata files (no signal data) and builds participant and dataset summary tables.
- **Part B: Seizure-detection pipeline.** Run the cells in order:

| Step | What it does |
| --- | --- |
| Install | Installs `pyedflib` (reads EDF signal files) and `xgboost` |
| Settings | All analysis settings in one place; connects to Google Drive so outputs survive a Colab disconnect |
| Step 0 | Clones the dataset metadata from OpenNeuro's GitHub mirror and downloads EDF signal files on demand |
| Step 1 | Reads every `*_events.tsv` file and builds the recording and seizure tables; defines target seizures (all focal seizures except focal-to-bilateral tonic-clonic) |
| Step 2 | Filters ACC/GYR (0.5–10 Hz) and EMG (20–100 Hz band-pass, 50 Hz notch), cuts 10-s windows every 5 s, removes poor-quality windows and extracts 52 features per window |
| Step 3 | 5-fold cross-validation split by participant; trains XGBoost on three sensor sets (ACC, ACC+GYR, ACC+GYR+EMG) plus random and movement-threshold baselines; tunes alarm thresholds on training participants only; scores seizures on held-out participants |
| Step 4 | Calculates sensitivity, false alarms per 24 h and detection latency with 95% participant-bootstrap confidence intervals (2,000 resamples), paired sensor comparisons and sensitivity by seizure type |
| Step 5 | Generates the two figures used in the report |

### Outputs (`/final/final outputs`)

| File | Contents |
| --- | --- |
| `recordings.csv` | All 2,850 recordings with their movement and EMG files and recording durations |
| `seizures.csv` | All 883 annotated seizures, with a flag marking the 822 target seizures |
| `preprocessing_log.csv` | One row per processed recording (2,508): sensors found, EDF type, windows kept and removed, and errors (9 recordings were too short to process) |
| `per_seizure.csv` | Every target seizure in the analysis cohort (730) for each model and false-alarm limit: detected or not, and detection latency |
| `per_recording.csv` | False alarms and monitored hours for each recording, model and false-alarm limit |
| `tuned_params.csv` | Alarm threshold and window count chosen in each fold, and the classifier that ran |
| `results_summary.csv` | Main results: sensitivity, false alarms per 24 h and median latency, with 95% CIs |
| `sensor_comparison.csv` | Paired differences in sensitivity between sensor sets, with 95% CIs |
| `sensitivity_by_type.csv` | Sensitivity by seizure type (focal motor, focal non-motor, motor signs unknown) |
| `fig1_dataset_quality.png` | Figure 1: target seizures analysed by type, and windows kept per recording |
| `fig2_primary_results.png` | Figure 2: sensitivity, false alarms and latency for each model, with 95% CIs |

## Final Analysis Cohort
- **114** of 125 participants, **2,485** recordings and **730** of 822 target seizures, with **9,839 hours** of monitoring
- Only recordings with complete ACC, GYR and EMG were analysed, so all three sensor sets were compared on identical data
- The independent case is the **participant**: all recordings from one person are always in the same training or test fold

## Key Results
| Model | Sensitivity at ≤ 1 / ≤ 5 / ≤ 10 false alarms per 24 h |
| --- | --- |
| Random alarms | 0.1% / 0.3% / 1.1% |
| Movement threshold | 0.8% / 1.5% / 1.5% |
| XGBoost: ACC | 0.7% / 5.8% / 13.8% |
| XGBoost: ACC + GYR (best) | 2.6% / 7.5% / 16.2% (95% CI 10.3–22.7%) |
| XGBoost: ACC + GYR + EMG | 1.9% / 7.3% / 15.6% |

- All XGBoost models detected seizures above chance, but every model missed more than 80% of seizures.
- Adding GYR improved sensitivity by about 2 percentage points (significant only at ≤ 1 false alarm per 24 h); adding EMG gave no improvement.
- Focal motor seizures were detected about three times as often as focal non-motor seizures (10.5% vs 3.2% for ACC + GYR at ≤ 5 false alarms per 24 h).
- Detected seizures were flagged a median of 46–64 s after onset, longer than the median seizure duration of 29 s.

## Software & Setup (Final)
- Python 3 on **Google Colab** (a 64-bit Python environment with at least 12 GB of RAM is needed)
- Packages: `pandas`, `numpy`, `scipy`, `matplotlib`, `requests`, `pyedflib`, `xgboost` (`pyedflib` and `xgboost` are installed by the notebook's install cell)
- `git` (used in Step 0 to download the dataset metadata)
- A Google account with Google Drive (outputs are saved to `MyDrive/bmen600_outputs`)

To install the packages outside Colab:
```
pip install pandas numpy scipy matplotlib requests pyedflib xgboost jupyter
```

## How to Run the Final Analysis
1. Open `final/BMEN600_Project_finalnotebook.ipynb` in Google Colab (**File → Upload notebook**).
2. Run the Part A cells to produce the participant summary tables (optional for Part B).
3. In the Part B settings cell, set `MAX_SUBJECTS = 10` for a quick test run (about 15–25 minutes), or `MAX_SUBJECTS = None` for the full analysis.
4. Run the install cell, the settings cell (allow the Google Drive pop-up), then Steps 0–5 in order.
5. Outputs and figures are written to `MyDrive/bmen600_outputs` (`results/` and `figures/` subfolders).

The full analysis downloads about 45 GB of signal data, one recording at a time, deleting each file after use, and takes several hours on free Colab. If Colab disconnects, re-run the install and settings cells and then the step that stopped; finished recordings and model folds are skipped. An internet connection is required.

## Final Limitations
- Sensitivity was low at every false-alarm limit, and seizure-type subgroups are small, so their estimates are less precise.
- All participants were recorded in hospital epilepsy monitoring units, so results may not carry over to daily life.
- Results come from a single cross-validation run (one random seed), and the nine sensor comparisons were not corrected for multiple testing.
- Signals were filtered forwards and backwards over whole recordings, so each window uses a few seconds of later signal; a real-time system would alarm slightly later than measured.
- Windows around non-target seizures were removed using the annotations, which may make false-alarm rates slightly optimistic.

## AI-Assisted Work
Claude (Anthropic) was used to debug and revise the final analysis code, and to help draft the report text and this README. The team ran the notebook end to end on Google Colab, and all results in this repository come from that run.
