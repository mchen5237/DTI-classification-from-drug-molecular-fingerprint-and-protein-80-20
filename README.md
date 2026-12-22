# Drug_Target_Interaction-from-drug-molecular-fingerprint-and-protein---Classification (80/20)

Classifies whether a compound–protein pair binds strongly (pKd ≥ 7) using drug fingerprints, protein sequence composition, Random Forest and XGBoost.

## Dataset

[BindingDB for Drug-Target Interaction (Kaggle)](https://www.kaggle.com/datasets/rajaryan2315/bindingdb-for-drug-target-interaction)

| Column | Description |

| `compound_iso_smiles` | Drug molecule as SMILES |
| `target_sequence` | Protein amino acid sequence |
| `affinity` | Binding affinity (pKd) |

The full set has 2,081,891 pairs. A random 20% sample (416,378) is used to limit memory use, and 416,351 remain after removing 27 invalid SMILES.

## Method

**Drug features**
- Binary Morgan fingerprint (radius 2, 2048 bits)
- Count Morgan fingerprint (radius 2, 2048 bits)
- MACCS keys (167 bits)

**Protein features**
- Amino acid composition, AAC (20)
- Dipeptide composition, DPC (400)
- AAC + DPC (420)

The 3 drug × 3 protein encodings give 9 feature sets, each evaluated with both models on a stratified 80/20 split (`random_state=42`).

## Results

| Model | Best feature set | Accuracy | ROC-AUC | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| Random Forest | Count Morgan+DPC | 0.8135 | 0.8925 | 0.7908 | 0.8033 | 0.7970 |
| XGBoost | Count Morgan+AAC+DPC | 0.7258 | 0.8073 | 0.6799 | 0.7521 | 0.7142 |

## How to run

1. Download the dataset from Kaggle. The notebook reads a cleaned file, `bindingdb_highconf_pKd_clean.csv`.
2. Open the notebook in Google Colab (a high-RAM runtime is recommended).
3. Set `file_path` to where you saved the CSV.
4. Run all cells in order.

**Requirements:** `rdkit`, `biopython`, `pandas`, `numpy`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`

## Limitations

- The split is random by pair, so the same drug or protein can appear in both training and test data. Scores likely overstate performance on unseen drugs or targets.
- Composition features ignore most of the protein sequence order.
- Hyperparameters were not tuned.
- System RAM required more than 126 GB.
