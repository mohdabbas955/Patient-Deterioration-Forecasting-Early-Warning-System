<div align="center">

# Patient Deterioration Forecasting & Early Warning System

**Machine Learning · Clinical Time-Series · Predictive Healthcare Analytics**

*Analysing the first 48 hours of patient observations to predict in-hospital outcome risk.*

![Project banner](assets/patient-deterioration-banner.png)

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Dataset](https://img.shields.io/badge/Dataset-PhysioNet%202012-159B9C)](https://physionet.org/content/challenge-2012/1.0.0/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🚦 End-to-End Workflow

> **The complete workflow is shown here at the top of the README** so visitors can understand the project immediately without scrolling through implementation details.

![End-to-end patient deterioration prediction workflow](assets/end-to-end-workflow.svg)

**Clinical records → Data parsing → Preprocessing → Model development → Evaluation and visualisation**

This repository implements a research-style, notebook-driven machine-learning workflow. It does **not** currently provide a deployed clinical application, real-time monitoring service, or production alerting system.

## 1. Project Overview

Patient deterioration can develop through changes in vital signs and laboratory measurements over time. This project explores whether patterns in multivariate clinical observations collected during the first 48 hours of a hospital stay can help predict the patient's eventual outcome.

The project uses the **PhysioNet/Computing in Cardiology Challenge 2012** dataset. The prediction task is a binary classification problem:

- `0` — discharged alive
- `1` — deceased in the hospital

The input contains irregularly sampled time-series observations, making data parsing, missing-value handling, temporal representation, and patient-level modelling important parts of the pipeline.

## 2. Problem Statement

Build and evaluate machine-learning models that use early clinical observations to estimate the risk of an adverse patient outcome.

### Project objectives

- Parse raw patient time-series records into a structured representation.
- Prepare the first 48 hours of clinical observations for analysis.
- Combine time-varying measurements with static patient attributes.
- Develop predictive models for patient-level outcome classification.
- Evaluate model performance and visualise patterns in the processed data and learned representations.

## 3. Dataset

| Attribute | Description |
|---|---|
| Dataset | PhysioNet / Computing in Cardiology Challenge 2012 |
| Observation window | First 48 hours |
| Dynamic variables | 37 clinical time-varying variables |
| Static variables | 4 patient attributes: age, gender, height, weight |
| Target | Binary patient outcome |
| Data characteristics | Multivariate, irregularly sampled time series |

The 37 dynamic variables include vital signs and laboratory measurements. Observations are not necessarily recorded at uniform time intervals, so the preprocessing pipeline must account for irregular sampling.

**Dataset access:** [PhysioNet 2012 Challenge](https://physionet.org/content/challenge-2012/1.0.0/)

Please review and comply with the dataset's access conditions and data-use requirements before downloading or redistributing data.

## 4. Workflow and Architecture

![Project architecture](assets/project-architecture.svg)

### Stage 1 — Data parsing

Raw challenge records are parsed into a structured form that can be used by downstream preprocessing and modelling steps.

### Stage 2 — Data preprocessing

The preprocessing modules prepare the clinical observations and patient-level attributes for model development. The repository also contains precomputed intermediate artefacts to avoid repeating computationally expensive preparation steps.

### Stage 3 — Model development

The notebooks contain the sequential experiments for model training. Run them in the documented order so that intermediate data and representations are generated before later experiments consume them.

### Stage 4 — Evaluation and visualisation

The final notebook evaluates the trained models and produces visual analysis. The repository includes visualisation utilities and example dimensionality-reduction plots such as t-SNE and UMAP.

## 5. Repository Structure

```text
Patient-Deterioration-Forecasting-Early-Warning-System/
│
├── data_parsing/             # Raw challenge data parsing
├── data_preprocessing/       # Data preparation and preprocessing
├── models/                   # Model implementations
├── notebooks/                # Sequential experiments and analysis
├── utils/                    # Shared helper functions
├── visualization/            # Visualisation utilities
│
├── assets/
│   ├── patient-deterioration-banner.png
│   ├── end-to-end-workflow.svg
│   └── project-architecture.svg
│
├── requirements.txt          # Python dependencies
├── LICENSE                   # Original MIT licence
└── README.md
```

The original repository also contains precomputed artefacts and supporting project documents. Preserve those files when transferring the project; the structure above highlights the main code areas and the README assets.

## 6. Getting Started

### Prerequisites

- Python 3.8 or later
- Git
- Jupyter Notebook
- PhysioNet 2012 Challenge dataset

### Clone the repository

After creating your renamed repository and copying the project files:

```bash
git clone https://github.com/<your-username>/Patient-Deterioration-Forecasting-Early-Warning-System.git
cd Patient-Deterioration-Forecasting-Early-Warning-System
```

### Create and activate a virtual environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS / Linux:

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Prepare the dataset

1. Obtain the PhysioNet 2012 Challenge dataset from the official source.
2. Follow the dataset's access and usage requirements.
3. Extract the data into the location expected by the parsing code.
4. Check the notebook and parsing configuration for the expected directory and file names before running the pipeline.

### Run the notebooks in sequence

Open Jupyter:

```bash
jupyter notebook
```

Run the notebooks in this order:

1. `1_data_parsing.ipynb`
2. `2_data_preprocessing.ipynb`
3. `3_model_training.ipynb`
4. `4_evaluation_and_visualization.ipynb`

Some notebook cells create intermediate files required by later notebooks. The original project documentation notes that pre-generated Parquet files and embeddings are supplied as alternatives to recomputing expensive intermediate outputs. If you choose to regenerate them, follow the instructions in the relevant notebook and keep the generated artefacts in the expected paths.

## 7. Visual Exploration

The repository includes visualisation utilities and example dimensionality-reduction outputs:

- **t-SNE:** a two-dimensional view of high-dimensional representations.
- **UMAP:** another low-dimensional representation useful for exploring structure in the learned feature space.

These plots can help inspect representation patterns. They should not be interpreted as proof of clinical separability or model reliability on their own.

## 8. Evaluation Considerations

Mortality prediction is a class-imbalance-sensitive task. Accuracy alone may be misleading, particularly when the adverse outcome is less frequent.

When reviewing or extending the experiments, consider reporting:

- AUROC
- Area under the precision-recall curve (AUPRC)
- Sensitivity / recall
- Specificity
- Precision
- F1-score
- Confusion matrix
- Calibration and threshold-dependent performance

Only report numerical results that are reproduced from the notebooks or project report. Do not insert illustrative or assumed performance values into the README.

## 9. Potential Extensions

The following are possible future improvements, not claims about features already implemented in this repository:

- Add a reproducible experiment configuration and fixed random seeds.
- Compare models using patient-level, leakage-aware validation.
- Add explicit missingness indicators and clinically motivated temporal features.
- Evaluate probability calibration and decision thresholds.
- Add explainability methods to help analyse influential measurements.
- Build a demonstration dashboard for retrospective research use.
- Validate generalisation across cohorts and time periods before considering any real-world use.

## 10. Responsible Use and Limitations

This is an educational and research-oriented machine-learning project. Its predictions must **not** be used as a substitute for clinical judgement, diagnosis, triage, or treatment decisions.

Important limitations include:

- The dataset represents a specific cohort and collection setting; performance may not generalise to other hospitals or populations.
- Missing and irregularly sampled observations can affect model behaviour.
- A predicted risk score is not a clinical diagnosis or a causal explanation.
- Any future clinical deployment would require independent validation, calibration, bias assessment, workflow evaluation, privacy and security review, and appropriate regulatory oversight.

## 11. Acknowledgement and Attribution

This project is based on the public repository [Thosam1/PhysioNet-ICU-Mortality-Prediction](https://github.com/Thosam1/PhysioNet-ICU-Mortality-Prediction) and the PhysioNet 2012 Challenge dataset. Retain the original author's attribution and the original MIT licence when reusing or modifying the source code. This README and its visual assets are a presentation/documentation layer; they do not imply that the underlying implementation was independently developed from scratch.

---

<div align="center">

**From clinical time-series to earlier risk insight.**

*Research • Predictive Modelling • Responsible Healthcare AI*

</div>
