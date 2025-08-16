# Interfacial Adhesion and Elastic Properties of Ti₃C₂Tₓ/Ceramic Heterostructures: A DFT–Machine Learning Integrated Approach

This repository contains data and code accompanying the manuscript submitted to *Computational Materials Science*.

> **Reproducibility note (CMS)**: The editors require that code and data used in the work be publicly available at the time of submission.  
> This repo provides a complete scaffold and scripts. **Before submission**, please populate the `data/` folders with your actual DFT inputs/outputs and the processed dataset CSV, then push this repository to GitHub (and optionally archive it on Zenodo for a citable DOI).

---

## 📁 Repository Layout

```
CMS-Ti3C2Tx-Ceramics-DFTML/
├── data/
│   ├── DFT_inputs/         # POSCAR/INCAR/KPOINTS (DO NOT include POTCAR)
│   ├── DFT_outputs/        # Representative OUTCAR/OSZICAR/CHGCAR/LOCPOT
│   └── processed/          # processed_dataset.csv (final ML dataset)
├── code/
│   ├── train_gbr.py        # Train GradientBoostingRegressor (GBR), save model
│   ├── shap_analysis.py    # Compute SHAP importances from saved model
│   ├── generate_figures.py # Make adhesion/mismatch and modulus plots
│   └── utils.py            # Helper functions (metrics, IO, plotting)
├── models/                 # Trained models saved here (e.g., GBR_model.pkl)
├── figures/                # Auto-generated figures saved here (PNG/SVG)
├── utils/
│   └── parse_vasp.py       # Minimal utilities to parse VASP OUTCAR energies
├── docs/
│   ├── DATA_AVAILABILITY.txt
│   ├── UPLOAD_TO_GITHUB.md
│   └── ZENODO_DOI_INSTRUCTIONS.md
├── requirements.txt
├── CITATION.cff
├── LICENSE                 # MIT for code
├── LICENSE_DATA            # CC BY 4.0 for datasets
└── .gitignore
```

---

## 🚀 Quick Start

1. **Create and activate** a clean Python environment (3.10+ recommended).
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Prepare your dataset:
   - Place representative **DFT input** files in `data/DFT_inputs/` (avoid including `POTCAR`, which is license-restricted).
   - Place representative **DFT output** files in `data/DFT_outputs/` (e.g., `OUTCAR`, `OSZICAR`, `CHGCAR`, `LOCPOT`) for several key interfaces.
   - Put your final ML table as **`data/processed/processed_dataset.csv`** with columns:
     ```
     interface_id,ceramic,termination,lattice_mismatch_percent,atomic_size_mismatch_delta,charge_transfer_e,adhesion_energy_J_per_m2,bulk_modulus_GPa,shear_modulus_GPa,youngs_modulus_GPa,pugh_ratio_B_over_G,debye_temperature_K
     ```

4. **Train the model** and export figures:
   ```bash
   python code/train_gbr.py
   python code/shap_analysis.py
   python code/generate_figures.py
   ```

Generated artifacts will appear in `models/` and `figures/`.

---

## 🧪 Reproducibility

- **DFT**: VASP (PAW-PBE). Provide representative inputs/outputs showing how adhesion energies were computed.  
  *Do not redistribute `POTCAR`.*
- **ML**: scikit-learn GradientBoostingRegressor. SHAP for explainability.

---

## 🔗 Citation

If you use this repository, please cite the paper (once published). See `CITATION.cff`.

---

## ⚖️ Licenses

- **Code**: MIT License (`LICENSE`)  
- **Data (including processed CSV and selected DFT outputs)**: CC BY 4.0 (`LICENSE_DATA`)

---

## 📄 Data Availability Statement (for your manuscript)

See `docs/DATA_AVAILABILITY.txt` for wording to paste into the manuscript.

---

## ✍️ Notes

- Include enough representative DFT inputs/outputs for reviewers to verify methodology.
- Ensure `processed_dataset.csv` matches what the paper reports.
- For a permanent, citable link, follow `docs/ZENODO_DOI_INSTRUCTIONS.md` to obtain a DOI and add it to the manuscript.
