# BCI Motor Prediction Model

This repository contains machine learning models for predicting motor imagery tasks from EEG (Electroencephalography) data. The models classify three states:
- **T0**: Rest
- **T1**: Left Fist (Motor Imagery)
- **T2**: Right Fist (Motor Imagery)

## Dataset

The dataset contains EEG recordings from multiple subjects performing motor imagery tasks. Each recording includes:
- 64 EEG channels
- Sampling rate: 160 Hz
- Three event types: T0 (rest), T1 (left fist), T2 (right fist)

## Features

- Data preprocessing using MNE-Python
- Multiple machine learning models:
  - Logistic Regression
  - Support Vector Machine (SVM)
  - Random Forest
  - k-Nearest Neighbors (k-NN)
  - Naive Bayes
  - Decision Tree
- Class imbalance handling with `class_weight='balanced'`
- Feature scaling with StandardScaler
- Detailed per-class performance metrics

## Installation

1. Clone this repository:
```bash
git clone https://github.com/shaamil101/BCI_Motor_Prediction_Model.git
cd BCI_Motor_Prediction_Model
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Open `train.ipynb` in Jupyter Notebook to:
- Load and preprocess EEG data
- Train multiple ML models
- Evaluate model performance with detailed metrics
- Diagnose class imbalance issues

## Requirements

See `requirements.txt` for the complete list of dependencies. Main packages include:
- numpy
- scipy
- scikit-learn
- mne (MNE-Python for EEG processing)
- pandas
- matplotlib
- seaborn

## Model Performance

The notebook includes diagnostic tools to analyze:
- Class distribution in the dataset
- Per-class precision, recall, and F1-scores
- Confusion matrices
- Model bias detection

## Notes

- The `files/` directory containing raw EEG data is excluded from git (see `.gitignore`)
- Data should be placed in the `files/` directory following the structure: `files/S{subject_id}/S{subject_id}R{run_id}.edf`

## License

[Add your license here]

