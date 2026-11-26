# Restor-Survival-Analysis
Clustered survival analysis of dental restoration longevity using Kaplan-Meier, Cox PH, and Weibull AFT).
* `RestorAI_Survival_Analysis.ipynb` — Complete data simulation, preprocessing, statistical diagnostics, and model benchmarking notebook.
* `checkpoint_km_curve.png` — Unadjusted Kaplan-Meier survival curves (Amalgam vs. Composite Resin).
* `checkpoint_forest_plot.png` — Cluster-adjusted Cox PH Hazard Ratios with 95% confidence intervals.

1. Clone this repository or download the `.ipynb` file:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/RestorAI-Survival-Analysis.git
   cd RestorAI-Survival-Analysis
   pip install numpy pandas matplotlib lifelines scikit-survival
   jupyter notebook RestorAI_Survival_Analysis.ipynb
