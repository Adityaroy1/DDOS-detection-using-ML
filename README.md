# CIC-DDoS2019 DDoS Detection with Random Forests

This repository contains the code, data artifacts, trained models, and evaluation outputs for a research study of binary DDoS detection on CIC-DDoS2019 flow records. The experiments compare feature subsets for Random Forest classifiers, with emphasis on detection quality and the effect of reducing the input feature count.

## Research scope

The target is binary classification of the supplied CIC-DDoS2019 flow records: benign traffic (0) versus DDoS/attack traffic (1). This is an offline dataset experiment. The repository does not implement live packet capture, streaming inference, or automatic mitigation.

The study evaluates a 65-feature baseline and two reduced feature sets: a ranked Top-10 subset and a 12-feature subset found by randomized feature exploration. Feature selection, cross-validation, hyperparameter tuning, and candidate decisions use the training split. The final report records the test split as held out for final evaluation.

## Reported final results

The checked-in final evaluation reports the following results on 306,201 test flows:

| Candidate | Features | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Top-10 | 10 | 0.977048 | 0.999661 | 0.972747 | 0.986020 | 0.995224 |
| Random_12_07 | 12 | 0.977107 | 0.999738 | 0.972743 | 0.986056 | 0.998620 |

These are the values recorded in `reports/final_evaluation/final_test_metrics.csv`. Inference timings are hardware- and environment-dependent; see the same CSV and the final evaluation report for the recorded measurements and timing definitions. Treat the test set as held out: do not use it to select or tune a new model.

## Repository layout

- `src/`: preprocessing, dataset audit, feature selection, cross-validation, tuning, and final evaluation scripts.
- `data/raw/`: included raw CIC-DDoS2019 Parquet files.
- `data/processed/phase3/`: prepared train/test datasets used by the experiments.
- `models/`: serialized experiment and final candidate models.
- `reports/`: dataset audit, preprocessing, model selection, tuning, validation, and final evaluation artifacts.
- `manuscripts/`: manuscript PDF prepared for submission.
- `tests/`: preprocessing checks.
- Root-level PDF files: project and dataset/preprocessing reference documents.

## Manuscript

The feature-selection study manuscript is included as [Aditya Roy's DDoS Feature Selection manuscript](manuscripts/Aditya_Roy_DDoS_Feature_Selection_Manuscript.pdf).

## Reproduce the final evaluation

Use Python 3.10 or newer in a virtual environment. From the repository root:

```bash
python -m venv .venv
# Activate the environment, then:
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The processed datasets, tuning metadata, baseline feature-importance report, and final model artifacts are included. To recreate the final candidate models and evaluation report from those inputs:

```bash
python src/train_and_evaluate_final.py
```

This command trains the two final candidate models from the training split and evaluates them against the test split, then writes model and report artifacts. Running it again repeats test evaluation; retain the checked-in evaluation as the published run unless a new experiment is intended.

To rebuild the processed data from the included raw files:

```bash
python src/preprocess.py
```

This overwrites the processed train/test datasets and preprocessing reports. Rebuilding earlier experimental stages is more computationally intensive; run the scripts in this order when needed:

```bash
python src/dataset_audit.py
python src/preprocess.py
python src/train_rf_baseline.py
python src/feature_selection_rf.py
python src/run_random_feature_selection.py
python src/analyze_random_feature_selection.py
python src/run_hyperparameter_tuning.py
python src/train_and_evaluate_final.py
```

The cross-validation scripts in `src/run_kfold_cv.py` and `src/run_kfold_cv_baseline65.py` provide additional validation analyses. Check each script's `--help` output for options. The default settings can take substantial time because they train many Random Forest configurations.

## Data and preprocessing

The preprocessing pipeline combines the supplied raw training and testing files according to their existing split, removes the documented globally constant columns, handles non-finite values using training-derived values, and writes Phase 3 Parquet files and audit reports. See `reports/preprocessing/` and `CEP_RF_Phase_3_Preprocessing_Description.pdf` for details.

CIC-DDoS2019 is a third-party dataset. Retain its original attribution and usage terms when redistributing this repository or its data. The PDF audit and project documents are included as supporting material.

## Limitations

- Results describe these dataset partitions and features; they do not establish performance on other networks, attack distributions, or future traffic.
- The strong performance should be interpreted in light of dataset construction and split design; it is not a guarantee of operational detection performance.
- The repository evaluates flow records in batch. It does not demonstrate real-time detection latency, edge deployment, or blocking effectiveness.
- Serialized scikit-learn models should only be loaded from trusted sources.

## Citation and attribution

Please cite the CIC-DDoS2019 dataset according to its official dataset documentation and cite the associated research work if you use or extend these experiments. Add the authors, institution, and formal research citation details here before external publication if they are required by your submission.

## License

No software license is currently provided in this repository. Add the license required by the project authors or institution before redistributing the code.
