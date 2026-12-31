# mlip-ts-search-workflow
Automated transition-state search and saddle-point refinement pipeline using universal MLIPs (MACE-MP-0), ASE, IDPP/CI-NEB, and Sella, demonstrated on a public benchmark system.
# Automated Transition-State Search Workflow (MLIP + ASE + CI-NEB + Sella)

> **Note on Confidentiality & Thesis Alignment:**  
> As part of my ongoing final-year BS–MS thesis at IIT Roorkee, I develop automated atomistic ML and active-learning workflows. Because the target systems, datasets, and computational results in my thesis are **pre-publication and confidential**, this repository demonstrates a **similar computational workflow** (ASE + universal MLIP + IDPP/CI-NEB + Sella saddle-point refinement + vibrational verification) on an **independent public benchmark system** (CO oxidation on Pt(111)). No proprietary structures or unpublished lab results are disclosed.

---

## Overview
Evaluating energy barriers and locating first-order saddle points using pure electronic-structure methods (DFT) is computationally expensive. This repository provides a self-contained, GPU-ready Google Colab / Python workflow that couples a universal **Machine Learning Interatomic Potential (MLIP)** with the **Atomic Simulation Environment (ASE)** to automate:

1. **Endpoint Geometry Optimization** (Initial State & Final State via `BFGS`)
2. **Minimum-Energy Path (MEP) Interpolation** (`IDPP`) and two-stage **Climbing-Image NEB (CI-NEB)** with the `FIRE` optimizer
3. **First-Order Saddle-Point Refinement** (`order=1`) using `Sella`
4. **Vibrational Frequency Verification** to confirm a true first-order saddle point (single imaginary mode)

---

## Technical Skillset Demonstrated
- **Atomistic Simulation & MLIPs:** ASE, MACE-MP-0 (`float64`), ORCA (DFT workflows), IDPP, two-stage CI-NEB, Sella saddle-point optimization, constraint handling (`FixAtoms`), vibrational analysis, HPC execution
- **ML & Data-Driven Chemistry:** Uncertainty-driven active-learning loop concepts, chemical data curation, leak-free validation splits (scaffold / composition / trajectory), error reporting in physical units (eV, kcal/mol, meV/atom)
- **Programming & Visualization:** Python, NumPy, PyTorch, Matplotlib

---

## Broader Research Interests
I am interested in R&D roles at the intersection of **computational chemistry, cheminformatics, and AI for science**, including:
- **MLIPs & Molecular Modeling:** Automated energy-barrier prediction, active learning, and atomistic simulation
- **Drug Discovery & ADMET:** Predictive modeling of **solubility**, **toxicity**, and physicochemical properties
- **Energy & Sustainability:** **Hydrogen storage** materials screening, **green properties**, and sustainability *(areas I am actively exploring)*

---

## Repository Structure
```text
mlip-ts-search-workflow/
├── mlip_ts_search_benchmark.ipynb   # Executed Google Colab notebook (with outputs & plots)
├── mep_pt111_co_oxidation.png       # Generated MEP & reaction coordinate plot
├── requirements.txt
└── README.md
