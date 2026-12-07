# Project-CYB-333# Network Intrusion Analysis with UNSW-NB15

Exploratory analysis and machine learning classification of network traffic using the UNSW-NB15 dataset.

## What this project does
- Loads and checks the UNSW-NB15 training and testing sets
- Compares normal and attack traffic (protocols, services, packet and byte counts)
- Trains a Random Forest to detect attacks (binary) and classify attack types (multiclass)
- Reports accuracy, precision, recall, and the most important features

## Setup
1. Install Python 3.9+ and VS Code with the Python and Jupyter extensions.
2. Create and activate a virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate        # Windows
   source .venv/bin/activate     # Mac/Linux
   ```
3. Install dependencies: `pip install -r requirements.txt`
4. Download the dataset (not included in this repo) from
   https://research.unsw.edu.au/projects/unsw-nb15-dataset
   and place these files in a `data/` folder:
   - `UNSW_NB15_training-set.csv`
   - `UNSW_NB15_testing-set.csv`
5. Open `analysis.ipynb`, select the `.venv` kernel, and run all cells.

## Project structure
```
.
├── analysis.ipynb
├── requirements.txt
├── README.md
├── .gitignore
├── data/        (not tracked; add the CSVs here)
└── figures/     (charts saved by the notebook)
```

## Dataset citation
Moustafa, N., and Slay, J. "UNSW-NB15: a comprehensive data set for network intrusion detection systems." Military Communications and Information Systems Conference (MilCIS), IEEE, 2015.

The dataset is free for academic research use; see the source page for terms.

## Results
Add your accuracy, key findings, and charts from `figures/` here.
