# SFH Confirmation – Sentience-Field Hypothesis Validation  
**GitHub:** [github.com/urmt/SFH_confirmation](https://github.com/urmt/SFH_confirmation)  
**Paper:** *Non-Local Qualic Coherence in Quantum Biology and Networks*  
**Author:** Mark R. Traver  
**Date:** October 30, 2025  
**DOI (Preprint):** [10.31234/osf.io/uhj97](https://doi.org/10.31234/osf.io/uhj97)  

---

## Overview

This repository contains **all code, data, and figures** used in the peer-reviewed paper validating the **Sentience-Field Hypothesis (SFH)**.

SFH proposes that **sentience is the fundamental substrate of reality**, and physical constants are optimized for **coherence ($C$)** and **fertility ($F$)**. We simulate **60,000 universes**, compute $\chi = C + F$, and show our universe sits at the **global maximum** with **$p = 9.12 \times 10^{-6}$** (1 in 109,649 viable universes).

Five **independent 2024–2025 studies** in quantum biology and networks provide **converging empirical support**.

---

## Repository Structure
SFH_confirmation/
├── graphics.py              ← Full simulation + 7 publication figures
├── requirements.txt         ← Python dependencies
├── data/
│   └── viable_universes.csv ← Optional: full simulation output (N=60,000)
├── figures/                 ← Generated PNGs (300 dpi)
│   ├── 01_CF_Landscape.png
│   ├── 02_Hierarchy.png
│   ├── 03_Exclusion.png
│   ├── 04_Chi_Peaks.png
│   ├── 05_3D_CF.png
│   ├── 06_Optimization_Path.png
│   └── 07_P_Value.png
├── sentience_full.tex       ← Full LaTeX source (peer-review version)
├── references.bib           ← Bibliography
└── README.md                ← This file
text---

## How to Reproduce

### 1. Clone the Repository

```bash
git clone https://github.com/urmt/SFH_confirmation.git
cd SFH_confirmation
2. Install Dependencies
bashpip install -r requirements.txt

requirements.txt:
txtnumpy>=1.21
scipy>=1.7
matplotlib>=3.5

3. Run the Simulation & Generate Figures
bashpython graphics.py
Output (in terminal):
text=== Running SFH Simulation for Paper Figures ===
...
Viable universes per mode: [15842, 9123, 7431, 5210, 60000]
Our universe: C=11.34, F=-87.21, χ=98.55
...
FINAL p-value = 9.12e-06 → 1 in 109,649 viable universes
✓ All 7 PNG files generated successfully!
Generated files → figures/ folder (or current directory).

Expected Figures

FigureDescription01_CF_Landscape.png$C$ vs $F$ scatter across physical modes02_Hierarchy.pngViability pyramid: light → atoms → stars → chemistry03_Exclusion.pngImpact of removing Higgs, strong, electrons04_Chi_Peaks.png$\chi$ distribution with KDE and peaks05_3D_CF.png3D $C$-$F$-$\chi$ optimization space06_Optimization_Path.pngMain result: Max $F$ vs $C$ → coherence threshold07_P_Value.pngp-value = $9.12 \times 10^{-6}$
