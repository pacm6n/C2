# DLC Assignment 1: Leakage-Free Data Preparation and MLP-Based Intrusion Detection

Course: Deep Learning in Cybersecurity (DLC), Astana IT University
Team: TODO (team name, members)
Repository: https://github.com/pacm6n/C2 (this folder: `dlc-a1/`)

## What this project does

A binary intrusion detector (BENIGN = 0, every attack = 1) is built on CIC-IDS2017. The project audits the dataset, builds train, validation and test sets that share no information, compares logistic regression, HistGradientBoosting and a PyTorch MLP, and measures how much a naive (leaky) pipeline inflates the results.

## Repository layout

## Data

- Dataset: CIC-IDS2017, archive `MachineLearningCSV.zip` (8 CSV files, 2,830,743 rows, 78 features plus `Label`).
- The dataset is **not** in the repository (see `.gitignore`). The CSV files must be in `data/MachineLearningCVE/`.
- Source used: the official CIC page requires a web form, so the archive was downloaded from a public Hugging Face mirror (`bencorn/CICIDS2017`, file `csvs/MachineLearningCSV.zip`). The official MD5 file could not be checked against this copy. The total row count (2,830,743) and the label counts match the official dataset.

```bash
mkdir -p data && cd data
wget -c https://huggingface.co/datasets/bencorn/CICIDS2017/resolve/main/csvs/MachineLearningCSV.zip
unzip MachineLearningCSV.zip      # creates data/MachineLearningCVE/ with 8 CSV files
cd ..
```

## Environment and hardware

| Item | Value |
|---|---|
| OS | Fedora Linux 44 (Workstation Edition) |
| CPU | 13th Gen Intel(R) Core(TM) i5-13500HX |
| CPU threads (`nproc`) | 20 |
| RAM | 15Gi |
| GPU | none (CPU only) |
| Python | 3.14.11 |

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cpu
```

PyTorch is the CPU build. At least 8 GB RAM is needed, 16 GB recommended. Notebook 06 needs the most memory (it holds the full dataset and a scaled copy).

## How to run (order matters)

Each notebook uses files written by the previous ones. Start Jupyter from this folder and, for each notebook in order, use **Kernel > Restart Kernel and Run All Cells**.

```bash
source .venv/bin/activate
jupyter lab
```

| # | Notebook | Reads | Writes | Expected run time |
|---|---|---|---|---|
| 1 | `01_data_audit.ipynb` | `data/MachineLearningCVE/*.csv` | nothing (audit table is printed) | TODO |
| 2 | `02_cleaning_splits.ipynb` | raw CSVs | `manifest/*`, `data/processed/X_*.npy`, `y_*.npz`, `pipeline.joblib` | TODO |
| 3 | `03_baselines.ipynb` | `data/processed/` | `data/processed/logreg.joblib`, `hist_gb.joblib`, `results/baselines.json`, `logreg_search.json`, `hgb_search.json` | TODO |
| 4 | `04_mlp.ipynb` | `data/processed/`, `results/baselines.json` | `data/processed/mlp_seed*.pt`, `results/mlp_runs.json`, `results/learning_curves.png` | TODO |
| 5 | `05_evaluation.ipynb` | all of the above | `results/test_results.json`, `results/confusion_matrix.png` | TODO |
| 6 | `06_leakage_experiment.ipynb` | raw CSVs, `results/` | `results/leakage_experiment.json` | TODO |

Headless alternative for one notebook:

```bash
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 --inplace 01_data_audit.ipynb
```

## Seeds and determinism

- `SEED = 42` is set for Python `random`, NumPy and PyTorch, and is used as `random_state` in every scikit-learn call (splits, logistic regression, HistGradientBoosting).
- The MLP is trained with seeds 42, 43 and 44; results are reported as mean and standard deviation.
- PyTorch uses a fixed thread count (`N_THREADS` in `04_mlp.ipynb`; evaluation reads it from `results/mlp_runs.json`).
- Training and inference times depend on the hardware and thread count; metrics can differ in the last digits between runs because of multi-threading.

## Main data decisions

Order of the cleaning steps: drop columns, then fix labels and negative values, then remove duplicates, then split, then fit the preprocessing on train only.

- Columns removed: exact duplicate columns (for example `Fwd Header Length.1`) and `Destination Port` (some attacks always use the same port, so the model could learn the port instead of the behaviour). Constant columns are removed inside the pipeline, learned from train.
- Labels: the broken characters in the three web attack labels are repaired. The original label is kept in the `attack` column, the binary target is `y`.
- Negative values: `Init_Win_bytes_*` = -1 is a placeholder (no TCP window), so it is kept as a flag column; other negatives are real errors, are flagged once and clipped at 0.
- Duplicates: exact duplicates are removed. Feature vectors that appear with both a benign and an attack label are dropped completely. Vectors that appear with several attack names (all attacks) keep one row, so every feature vector exists once.
- Split: 70 / 15 / 15, stratified by the attack label, seed 42.
- Preprocessing (fitted on train only): infinity to NaN, median imputation, log1p, removal of constant features, standard scaling.
- Decision threshold: one per model, chosen on the validation set (rule `RULE` in `05_evaluation.ipynb`, default maximum F1) and applied unchanged to the test set.
- The test set is evaluated once, in `05_evaluation.ipynb`.

## Leakage checks and the split manifest

- `02_cleaning_splits.ipynb` hashes every feature vector and shows that no hash appears in more than one split (the overlap check prints 0 / 0 / 0).
- `manifest/split_manifest.npz` stores the row hashes of the train, validation and test splits, and `manifest/split_manifest.json` stores the seed, the sizes and a SHA-256 checksum for each split. The splits can be rebuilt by hashing the cleaned rows and selecting the rows whose hash is listed for each split.

## Results

All numbers are produced by the notebooks and stored in `results/`. They are summarized in the report.

## References

- Sharafaldin, Lashkari, Ghorbani (2018). Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization. ICISSP.
- Engelen, Rimmer, Joosen (2021). Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study.
- Arp et al. (2022). Dos and Don'ts of Machine Learning in Computer Security. USENIX Security.
