# Molecular Machine Learning: GNN Property Prediction & Active Learning Screening

This repository documents two computational chemistry and machine learning workflows focused on cost-efficient virtual screening and molecular property prediction using **RDKit**, **PyTorch Geometric**, and **DeepChem / MoleculeNet**.

> **Status:** Methodology and benchmark metrics are documented below. Full interactive Google Colab notebook execution is currently pending environment dependency cleanup.

---

## 1. Active Learning for Cost-Efficient Virtual Screening

**Dataset:** MoleculeNet **ESOL** (1,128 molecules, aqueous solubility `LogS`)

### Approach
* **Molecular Featurization:** Generated 1,024-bit RDKit Morgan fingerprints (**ECFP4**, radius = 2).
* **Surrogate Model:** 50-tree Random Forest Regressor predicting aqueous solubility along with tree-variance uncertainty estimates.
* **Acquisition Function:** Upper Confidence Bound (UCB): $\mu + 1.0\sigma$.
* **Closed-Loop Protocol:** Initialized with $N = 30$ random seed molecules, selecting a batch size of $B = 20$ molecules per round across **15 active learning iterations** (330 total molecules tested, ~29% of the library).

### Key Results
* **Active Learning (UCB):** Recovered **~95 of 114** top-10% solubility hits (**~83% recall**) within a 330-molecule budget.
* **Random Baseline:** Recovered **~32 of 114** hits (**~28% recall**) under the same budget.
* **Impact:** Achieved nearly a **3× improvement** in hit discovery efficiency compared to random screening.

---

## 2. GNN Drug Discovery & Molecular Property Prediction

**Stack:** `PyTorch Geometric`, `RDKit`, `DeepChem` / `MoleculeNet`

### A. Aqueous Solubility Regression (ESOL)
* **Architecture:** 3-layer Graph Convolutional Network (`GCNConv`) with global mean pooling, trained directly on molecular graphs derived from SMILES strings (no manual descriptor engineering).
* **Training:** 100 epochs on CUDA.
* **Performance:**
  * **Test MAE:** `0.99`
  * **Train MSE:** `1.42`
* **Sample SMILES Inference (`LogS`):**
  * **Caffeine:** `-0.909`
  * **Aspirin:** `-1.696`
  * **Ibuprofen:** `-2.207`

### B. Multi-Task Toxicity Screening (Tox21)
* **Dataset:** Tox21 (12 biological assay toxicity targets).
* **Architecture:** 3-layer `MultiTaskToxGCN` trained with a custom **Masked Binary Cross-Entropy (BCE) loss** to handle missing (`NaN`) assay labels across targets.
* **Performance:** Achieved **0.7417 Test Mean ROC-AUC** in 30 epochs.

---

## Tech Stack
* **Languages:** Python
* **ML & Graph Learning:** PyTorch, PyTorch Geometric, scikit-learn
* **Cheminformatics:** RDKit, DeepChem (`MoleculeNet`)
* **Data Handling:** NumPy, Pandas

---

## Author
**Yerrapragada Meghana**  
BS–MS (Chemical Sciences), Indian Institute of Technology Roorkee  
Email: `yerrapragada_m@cy.iitr.ac.in`
