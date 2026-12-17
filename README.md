# Molecular Docking & Deep Learning Scoring with GNINA: EGFR (4HJO) + Osimertinib

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jianurr/gnina-egfr-docking-tutorial/blob/main/notebooks/GNINA_EGFR_Osimertinib_Tutorial.ipynb)

A complete, reproducible Google Colab tutorial for running GPU-accelerated molecular docking and 3D Convolutional Neural Network (CNN) scoring using **GNINA (v1.3.3)**. This walkthrough demonstrates docking the 3rd-generation EGFR tyrosine kinase inhibitor **Osimertinib (AZD9291)** into the **EGFR kinase domain (PDB: 4HJO)**.

---

## Overview

**GNINA** is a fork of Smina and AutoDock Vina that integrates **3D Convolutional Neural Networks (CNNs)** to score and rank protein–ligand binding poses. Instead of relying solely on classical empirical scoring functions, GNINA evaluates 3D atomic density grids to provide pose plausibility (`CNNscore`), predicted binding affinity (`CNNaffinity`), and a combined virtual screening metric (`CNN_VS`).

### Target & Ligand
* **Receptor:** *Homo sapiens* Epidermal Growth Factor Receptor (EGFR) tyrosine kinase domain (`PDB ID: 4HJO`, Chain A, X-ray diffraction at **2.75 Å** resolution).
* **Reference Ligand (Binding Site):** Co-crystallized **Erlotinib** (`AQ4`), used with `--autobox_ligand` to define the active site automatically.
* **Docked Ligand:** **Osimertinib (AZD9291)** (`C28H33N7O2`, PubChem CID: `71496458`).

> **Scientific Note:** `4HJO` captures an inactive EGFR conformation co-crystallized with erlotinib. Standard GNINA performs **non-covalent** docking; osimertinib's irreversible covalent bond formation with Cys797 is not explicitly modeled in this tutorial.

---

## Repository Structure

```text
gnina-egfr-docking-tutorial/
├── README.md                                  # Project overview & score interpretation guide
├── requirements.txt                           # Python dependencies
├── .gitignore                                 # Ignored temporary/system files
├── notebooks/
│   └── GNINA_EGFR_Osimertinib_Tutorial.ipynb  # Step-by-step Google Colab tutorial
├── data/
│   ├── receptors/
│   │   ├── 4HJO.pdb                           # Raw PDB structure from RCSB
│   │   └── receptor.pdb                       # Cleaned receptor (protein ATOM lines)
│   └── ligands/
│       ├── ref_erlotinib.pdb                  # Extracted co-crystallized AQ4 ligand
│       └── osimertinib.sdf                    # 3D MMFF94-minimized Osimertinib
└── results/
    ├── osimertinib_docked.sdf                 # Top 9 docked poses with Vina & CNN scores
    ├── docking_scores.csv                     # Parsed docking results table
    └── docking_scores_plot.png                # Pose score vs. CNN affinity chart
```

---

## Workflow Summary

1. **Environment & GPU Setup:** Configure a Colab T4 GPU runtime, install `py3Dmol`, `rdkit`, `pandas`, and `matplotlib`, download the GNINA `v1.3.3` static binary, and link CUDA 12 runtime libraries (`nvidia-cuda-runtime-cu12`).
2. **Receptor Preparation:** Download `4HJO.pdb` from RCSB, strip solvent/heterogens into `receptor.pdb`, and extract `AQ4` into `ref_erlotinib.pdb`.
3. **Ligand Preparation:** Generate a 3D conformer of Osimertinib from its canonical SMILES using RDKit (`ETKDGv3`) and energy-minimize with the `MMFF94` force field.
4. **Docking & CNN Scoring:** Run GNINA with `--autobox_ligand`, `--autobox_add 4`, `--exhaustiveness 16`, and `--num_modes 9`.
5. **Analysis & Visualization:** Parse `osimertinib_docked.sdf` into `docking_scores.csv`, plot `CNNscore` vs. `CNNaffinity`, and inspect the top pose overlaid with Erlotinib in 3D using `py3Dmol`.

6. ## Adapting This Workflow for Any Protein or Ligand

This tutorial is fully reproducible for **any protein–ligand system of your interest**. To run it on your own target and compound, update only three inputs in the notebook:

1. **Receptor PDB ID (Step 2):** Replace `4HJO` with your target PDB ID from RCSB (or upload your own `.pdb` file).
2. **Reference Ligand ID (Step 3):** Replace `"AQ4"` with the 3-letter `HETATM` residue name of your structure's co-crystallized ligand. *(If your structure has no bound ligand, replace `--autobox_ligand` in Step 5 with `--center_x`, `--center_y`, `--center_z`, and `--size_x/y/z`.)*
3. **Ligand SMILES (Step 4):** Replace the Osimertinib SMILES string with the canonical SMILES of your ligand (or load your own `.sdf` file directly).

> **Note:** For targets with multiple chains, essential metal ions/cofactors, or missing residues near the active site, perform standard receptor cleaning (e.g., chain selection and protonation) before docking.

---

## How to Interpret GNINA Scores

| Metric | Units / Range | Interpretation |
| :--- | :--- | :--- |
| **`minimizedAffinity`** (Vina) | `kcal/mol` (more negative = better) | Classical empirical binding energy. Positive values typically indicate steric clashes. |
| **`CNNscore`** | `0.0` to `1.0` (higher = better) | Predicted probability that the 3D pose is within 2 Å of the native pose (pose quality, **not** potency). Values > 0.5 are reasonable; > 0.7 indicate strong pose confidence. |
| **`CNNaffinity`** | `pK` units (higher = better) | Predicted binding affinity (`pK = -log10(Kd)`). For example, `6` ≈ 1 µM, `7` ≈ 100 nM, `9` ≈ 1 nM. |
| **`CNN_VS`** | Unitless (higher = better) | Virtual screening score (`CNNscore × CNNaffinity`), rewarding poses that are both well-placed and tightly bound. |

**Best Practice:** Always inspect or filter poses by **`CNNscore`** first to confirm the 3D geometry is physically plausible before ranking by **`CNNaffinity`**.

---

## Results Visualization

Once you run the notebook and add your generated `results/docking_scores_plot.png` file, it will automatically display here:

![Docking Scores Plot](results/docking_scores_plot.png)

---

## References

1. McNutt, A.T., Li, Y., Meli, R., Aggarwal, R., & Koes, D.R. **GNINA 1.3: the next increment in molecular docking with deep learning.** *Journal of Cheminformatics* 17, 28 (2025). https://doi.org/10.1186/s13321-025-00973-x
2. McNutt, A.T., Francoeur, P., Aggarwal, R. et al. **GNINA 1.0: molecular docking with deep learning.** *Journal of Cheminformatics* 13, 43 (2021). https://doi.org/10.1186/s13321-021-00522-2
3. GNINA GitHub Repository: https://github.com/gnina/gnina
4. RCSB PDB Entry `4HJO`: https://www.rcsb.org/structure/4HJO
