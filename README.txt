# README - Hierarchical MLE Analysis of China vs G7+South Korea

## Overview
This repository contains a hierarchical Maximum Likelihood Estimation (MLE) framework designed to analyze the heterogeneous distributions of key economic variables (EBIT, R&D, PP&E, Personnel, Revenue) across publicly listed firms in China and G7+South Korea over the 2015-2024 period.

The model dynamically partitions each variable into two blocks at an optimally determined threshold, modeling each block with Gamma mixtures whose component counts are selected through a combined BIC+KS criterion. For variables with negative values (e.g., EBIT, EBIT/Revenue), a two-part model combines Student-t distributions for losses with hierarchical Gamma mixtures for profits.

Covariances are obtained indirectly through direct modeling of product variables (Z = X * Y), avoiding arbitrary copula specifications.

---

## Key Features
- Adaptive threshold optimization (60-90%) for each variable
- Intra-block selection of mixture components using BIC + KS rule
- Two-part model for variables with negative values
- Bootstrap validation (firm-level cluster bootstrap, 1000 iterations)
- Mediation analysis (Personnel -> R&D/PP&E -> EBIT) with Sobel test
- Mirror plot visualization comparing distributions (inter-zone and intra-zone)
- PPP conversion (3.91 RMB/$) for cross-economy comparison
- Flexible comparisons (China vs West, 2015 vs 2023, any custom pair)

---

## Repository Structure
Hierarchical-MLE-China-vs-G7/
├── data/
│ ├── china_panel_218.csv (China dataset, 2188 firms, 2015-2024)
│ └── g7_panel_341.csv (G7+South Korea dataset, 341 firms, 2015-2024)
├── results/ (MLE results, covariances, correlations)
├── figures/ (Generated plots: PDF/PNG)
├── parameters/ (Extracted model parameters in JSON)
├── bootstrap_results/ (Bootstrap distributions and histograms)
├── west_china_hierarchical_mle_periode_correct_definitif.py (Main analysis)
├── west_china_hierarchical_miror_plot.py (Mirror plot generation)
├── west_china_bootstrap_comparaison_corrige.py (Bootstrap validation)
├── requirements.txt
└── README.md
Dependencies
numpy, pandas, scipy, scikit-learn

matplotlib, seaborn

statsmodels

google-colab (if running on Colab)

Methodology
1. Hierarchical Two-Block Model
Each variable is split into two blocks at an optimal threshold T:
Complete Distribution: [Block 1 (T%)][Block 2 (100-T%)]
Threshold T is chosen to maximize the minimum KS p-value of both blocks.

2. Gamma Mixture within Blocks
Each block is modeled as a mixture of K Gamma distributions. K is selected via BIC + KS rule (if KS p-value < 0.05, increase K).

3. Two-Part Model for Negative Values
For variables with losses (e.g., EBIT):
f(x) = prop_neg * f_Student(x) + prop_pos * f_Gamma_hierarchical(x)

4. Covariance via Products
Covariances are computed using product variables Z = X * Y:
Cov(X,Y) = E[XY] - E[X]E[Y]

5. Mediation Analysis
Two mediation models are estimated for each zone:

R&D as mediator: Personnel -> R&D -> EBIT

PP&E as mediator: Personnel -> PP&E -> EBIT

6. Bootstrap Validation
Firm-level cluster bootstrap (1000 iterations) with percentile confidence intervals.

Scripts Description
1. Main Analysis Code
File: west_china_hierarchical_mle_periode_correct_definitif.py

This is the core script that performs the complete hierarchical MLE analysis for both zones.

Functions:

Loads and prepares data from china_panel_218.csv and g7_panel_341.csv

Implements all MLE classes (StudentTMLE, GammaMixture, HierarchicalGamma, TwoPartModel)

Performs adaptive threshold optimization (60-90%) for each variable

Selects optimal number of mixture components using BIC+KS rule

Calculates expectations, variances, covariances, and correlations

Performs mediation analysis (Personnel -> R&D/PP&E -> EBIT)

Saves all results to /results/ folder

Exports model parameters to /parameters/ folder for later use

Outputs:

MLE_results_{zone}_{period}.csv - Model fit, structures, thresholds

covariances_{zone}_{period}.csv - Covariances between variables

correlations_{zone}_{period}.csv - Pairwise correlations

correlation_matrix_{zone}_{period}.csv - 4x4 correlation matrix

mediation_RD_{zone}_{period}.csv - R&D mediation results

mediation_PPE_{zone}_{period}.csv - PP&E mediation results

JSON parameter files for each variable/zone/period

Usage:
python west_china_hierarchical_mle_periode_correct_definitif.py

2. Mirror Plot Generation
File: west_china_hierarchical_miror_plot.py

This script generates black & white mirror plots comparing distributions from different zones and periods.

Features:

Loads pre-computed parameters from /parameters/ folder

Supports inter-zone comparisons (China vs West)

Supports intra-zone comparisons (2015 vs 2023 for same zone)

Flexible selection of any pair (zone1/year1 vs zone2/year2)

Reconstructs density functions from saved parameters

Highlights tail regions (default: >80th percentile)

Professional black & white styling suitable for academic publication

Visual elements:

First distribution: gray dashed line

Second distribution: solid black line

Shaded zone: light gray for tail region

Grid: light gray dotted lines

Mean values displayed in legend

Usage examples:
python west_china_hierarchical_miror_plot.py --zone1 china --year1 2023 --zone2 west --year2 2015
python west_china_hierarchical_miror_plot.py --zone1 china --year1 2023 --zone2 china --year2 2015
python west_china_hierarchical_miror_plot.py --zone1 west --year1 2023 --zone2 west --year2 2015

Outputs:

mirror_{zone1}{year1}_{zone2}{year2}.pdf - Vector PDF for publication

mirror_{zone1}{year1}_{zone2}{year2}.png - PNG preview

3. Bootstrap Validation
File: west_china_bootstrap_comparaison_corrige.py

This script performs firm-level cluster bootstrap validation to assess the robustness of mediation effects.

Features:

Cluster bootstrap by firm (preserves temporal structure)

1000 bootstrap iterations

Computes 95% confidence intervals using percentile method

Generates bootstrap distribution histograms

Tests significance of direct, indirect, and total effects

Compares MLE estimates with bootstrap confidence intervals

Bootstrap methodology:
For each iteration b = 1 to 1000:
1. Resample firms WITH replacement
2. Include ALL years for selected firms
3. Re-estimate mediation model
4. Store coefficients (a, b, direct, indirect, total)

After all iterations:
- Compute mean of each coefficient
- Compute 2.5th and 97.5th percentiles for 95% CI
- Effect is robust if CI excludes zero

Outputs:

bootstrap_{zone}_{mediator}_results.csv - All bootstrap iterations

bootstrap_{zone}_{mediator}_summary.csv - Means and confidence intervals

bootstrap_histogram_{zone}_{mediator}.pdf - Distribution histograms

bootstrap_comparison_{zone}_{mediator}.csv - MLE vs Bootstrap comparison

Usage:
python west_china_bootstrap_comparaison_corrige.py --zone china --mediator rd
python west_china_bootstrap_comparaison_corrige.py --zone west --mediator ppe
python west_china_bootstrap_comparaison_corrige.py --all

Output Files Summary
File Pattern	Description	Generated By
MLE_results_{zone}_{period}.csv	Model fit, structures, thresholds	Main script
covariances_{zone}_{period}.csv	Covariances between variables	Main script
correlations_{zone}_{period}.csv	Pairwise correlations	Main script
correlation_matrix_{zone}_{period}.csv	4x4 correlation matrix	Main script
mediation_RD_{zone}_{period}.csv	R&D mediation results	Main script
mediation_PPE_{zone}_{period}.csv	PP&E mediation results	Main script
{zone}_{year}_ebit_revenue.json	Model parameters for mirror plot	Main script
mirror_{zone1}{year1}_{zone2}{year2}.pdf	Mirror plot	Mirror script
bootstrap_{zone}_{mediator}_results.csv	Bootstrap iterations	Bootstrap script
bootstrap_{zone}_{mediator}_summary.csv	Bootstrap statistics	Bootstrap script
bootstrap_histogram_{zone}_{mediator}.pdf	Bootstrap distribution	Bootstrap script
Quick Start Guide
Step 1: Run Main Analysis
python west_china_hierarchical_mle_periode_correct_definitif.py

Step 2: Generate Mirror Plots
python west_china_hierarchical_miror_plot.py --zone1 china --year1 2023 --zone2 west --year2 2015
python west_china_hierarchical_miror_plot.py --zone1 china --year1 2023 --zone2 china --year2 2015

Step 3: Validate with Bootstrap
python west_china_bootstrap_comparaison_corrige.py 

Citation
If you use this code, please cite:
@article{laanait2025hierarchical,
title={Hierarchical Modeling of Firm Heterogeneity: A Comparative Study of China and G7+South Korea},
author={Your Name},
year={2025}
}

Contact
For questions or collaborations, please contact:
Lahoussine Laanait - lahoussinelaanait@gmail.com

License
This project is licensed under the MIT License.



