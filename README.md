# In Silico Screening of *Piper auritum* Essential Oil Constituents Against Prostanoid Pathway Enzymes

![Conference](https://img.shields.io/badge/Presented_at-C2B2_2025_(COB_135)-navy)
![Engine](https://img.shields.io/badge/Docking-AutoDock_Vina-green)
![Tools](https://img.shields.io/badge/Analysis-RStudio_%7C_fpocket_%7C_ProTox--3.0-teal)
![Affiliation](https://img.shields.io/badge/Research_Group-BIODEN_Unicauca-blu)

## Overview
Non-steroidal anti-inflammatory drugs (NSAIDs) such as aspirin and ibuprofen alleviate prostaglandin-mediated inflammation ($\text{PGE}_2$) but carry gastrointestinal and cardiovascular risks due to non-selective **COX-1** inhibition. 

This repository documents the computational workflow and summary findings of an *in silico* multitarget screening evaluating **30 bioactive constituents** from the essential oil of *Piper auritum* Kunth (Piperaceae) against five key enzymes of the prostanoid biosynthesis and degradation pathway, benchmarked against clinical reference drugs (**Aspirin** and **Ibuprofen**).

> **Academic Attribution:** Presented at the *VI Congreso Colombiano de Bioquímica y Biología Molecular (C2B2 2025)*, Medellín, Colombia (Poster Code: `COB 135`).  
> **Authors:** Sebastián Scalante-Aguillón¹, Willian Orlando Castillo-Ordóñez, Ph.D.¹ (*¹Programa de Biología, Semillero BIODEN, Universidad del Cauca*).

---

## 1. Target Enzymes & Biological Rationale
The screening encompassed five enzymes governing prostanoid synthesis, action, and metabolic inactivation:
1. **COX-1** (*Constitutive cyclooxygenase* — off-target safety control)
2. **COX-2** (*Inducible cyclooxygenase* — primary anti-inflammatory target)
3. **mPGES-1** (*Microsomal prostaglandin E synthase-1*)
4. **15-PGDH** (*15-Hydroxyprostaglandin dehydrogenase*)
5. **PTGR-2** (*Prostaglandin reductase 2*)

---

## 2. Computational Pipeline
1. **Ligand Curation & ADMET Filtering:**
   - 30 volatile phytochemicals identified via literature mining (Scopus) and retrieved from **PubChem**.
   - Geometry optimization and *in silico* toxicological profiling performed using **ProTox-3.0**.
2. **Receptor Preparation & Binding Pocket Detection:**
   - Crystal structures retrieved from the **RCSB Protein Data Bank (PDB)** based on biological relevance and crystallographic resolution.
   - Catalytic/allosteric binding pockets predicted and cross-validated using **`fpocket`**, followed by protonation and charge assignment in **AutoDockTools**.
3. **Molecular Docking & Statistical Post-Processing:**
   - Blind/targeted grid box simulations executed in **AutoDock Vina**.
   - Binding free energy distributions ($\Delta G$, $\text{kcal/mol}$), hierarchical clustering heatmaps, and ligand rank-shift analyses generated in **RStudio**; structural visualization rendered in **PyMOL** and **Python Molecular Viewer**.

---

## 3. Key Benchmark Results (Top Conformations)
Several sesquiterpenes from *P. auritum* matched or outperformed aspirin and ibuprofen across **COX-2**, **15-PGDH**, and **PTGR-2**, while exhibiting lower affinity toward **COX-1** and **mPGES-1** ($\sim -5.0\text{ kcal/mol}$), suggesting a favorable selectivity profile:

| Target Enzyme | Top Phytochemical / Control | Best Binding Affinity $\Delta G$ ($\text{kcal/mol}$) | Structural & Selectivity Interpretation |
| :--- | :--- | :---: | :--- |
| **15-PGDH** | **delta-Cadinene** | **-8.65** | Strongest overall affinity; high geometric cluster consistency |
| **COX-2** | **delta-Cadinene** | **-8.13** | Outperforms/matches standard NSAID controls in the active pocket |
| **PTGR-2** | **alpha-Copaene** | **-7.87** | High affinity with convergent binding poses |
| **COX-1** | Aspirin *(Reference Control)* | -6.84 | Phytochemicals showed weaker binding (kcal/mol), minimizing off-target risk |
| **mPGES-1** | *trans*-Caryophyllene | -5.19 | Discrete interaction profile across evaluated terpenes |

*Additional top-performing candidates across the prostanoid pathway included **$\alpha$-humulene**, **aromadendrene**, and **caryophyllene oxide**.*

---

## 4. Repository Structure
```text
molecular-docking-workflow/
├── README.md                        # Study overview, methodology, and C2B2 2025 benchmark results
└── scripts/
    └── affinity_summary_analysis.R  # R script for ranking ligands and filtering selective COX-2/COX-1 candidates
