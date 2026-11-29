# ECG Arrhythmia Classification (Binary and 5-Class)

Course project for Foundations of Biomedical AI, University of Florida.
Author: [Your name]

## Overview
This project classifies individual heartbeats from electrocardiogram (ECG) signals
using machine learning. Two tasks are compared:
1. **Binary:** Normal vs. Arrhythmia
2. **5-class:** Normal, Supraventricular ectopic, Ventricular ectopic, Fusion, Unknown

Models compared: Always-Normal baseline, Logistic Regression, K-Nearest Neighbors,
Random Forest, XGBoost, and a 1D Convolutional Neural Network.

Best models (selected on validation data only):
- Binary: [model], test accuracy [x.xxx], macro-F1 [x.xxx]
- 5-class: [model], test accuracy [x.xxx], macro-F1 [x.xxx]

## Dataset
- Name: ECG Heartbeat Categorization Dataset (Kaggle, `shayanfazeli/heartbeat`)
- Source: MIT-BIH Arrhythmia Database, preprocessed by Kachuee et al. (2018)
- Each row is one heartbeat: 187 signal values (scaled 0-1, 125 Hz) and a class label
  in the last column. Files have no header row.
- Files used: `mitbih_train.csv` (~87,554 beats) and `mitbih_test.csv` (~21,892 beats)
- Labels: 0 = Normal, 1 = Supraventricular, 2 = Ventricular, 3 = Fusion, 4 = Unknown
- The full dataset downloads automatically in the notebook (no manual download needed).
- `sample_mitbih_2000beats.csv` is a 2,000-beat sample included for quick inspection.

## How to run (step by step)
1. Go to https://colab.research.google.com and sign in with a Google account.
2. Choose **File → Upload notebook** and upload `arrhythmia_classification.ipynb`.
3. Keep the default (CPU) runtime. Do not switch runtimes partway through.
4. Choose **Runtime → Run all**. The first cell installs the needed packages.
5. The notebook downloads the dataset through `kagglehub`. If it asks for Kaggle
   credentials, create a free Kaggle account, then follow the prompt, or use the
   backup loading cell described in the notebook.
6. Total run time is about 45-60 minutes, mostly for the neural network.
   Results vary slightly between runs (random seed is fixed at 42 where possible).

## Notebook structure
1. Load data and run quality checks (missing values, duplicates, class balance)
2. Stratified 85/15 train/validation split; the official test file is used once at the end
3. Imbalance handling with class weights; PCA (fit on training data only)
4. Models and evaluation on validation data
5. Final test-set evaluation (ROC, precision-recall, confusion matrices, error analysis)

## Evaluation metrics
Accuracy, macro-F1, Matthews correlation coefficient (MCC), sensitivity, specificity,
area under the ROC curve (AUROC), and area under the precision-recall curve (AUPRC).
Accuracy alone is misleading because about 83% of beats are Normal.

## Requirements
Python 3, numpy, pandas, matplotlib, scikit-learn, xgboost, tensorflow, kagglehub
(all pre-installed in Colab except kagglehub, which the first cell installs).

## Limitations
- The dataset has no patient identifiers, so beats from the same patient may appear in
  both training and test data, which can make results optimistic.
- Single-lead signals from a limited number of patients.

## References
- Moody GB, Mark RG. The impact of the MIT-BIH Arrhythmia Database. IEEE Eng Med Biol Mag. 2001.
- Kachuee M, Fazeli S, Sarrafzadeh M. ECG Heartbeat Classification: A Deep Transferable
  Representation. IEEE ICHI. 2018.
- Hannun AY et al. Cardiologist-level arrhythmia detection and classification in
  ambulatory electrocardiograms using a deep neural network. Nat Med. 2019.
