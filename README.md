# 🧪 Virtual Molecular Library & MolLogP Prediction

This project generates a virtual library of molecules from chemical scaffolds and substituents using RDKit (`Chem.molzip`), deduplicates canonical structures prior to splitting, computes molecular descriptors, and trains a Random Forest regressor to approximate RDKit-computed lipophilicity (`RDKit_MolLogP`).

## 🚀 Steps

1. Scaffold-based combinatorial library assembly with `Chem.molzip` and removal of dummy atoms (`*`)
2. Canonical SMILES deduplication before train/test splitting (80/20 split, zero train/test overlap)
3. Molecular descriptor calculation and Lipinski rule evaluation (RDKit)
4. Random Forest regression for `RDKit_MolLogP` prediction
5. Feature importance analysis (chemical descriptor relevance)
6. Tanimoto similarity & chemical diversity visualization

## 📊 Results

- **Evaluated combinations:** 1,452
- **Unique molecules (canonical SMILES, post-deduplication):** 990
- **Remaining dummy atoms:** 0
- **Train/test overlap:** 0
- **Target:** `RDKit_MolLogP` (RDKit-calculated descriptor; experimental logP is not used)
- **R² (test):** 0.9344
- **MAE (test):** 0.1525

## 🧰 Tools & Libraries

Python · RDKit · scikit-learn · pandas · seaborn · matplotlib

## 👤 Author

Gaetano Lentini  
Drug Discovery & Data Science Enthusiast  
📬 LinkedIn
