# Emir Kaan Türkoğlu

Chemical Engineering & Machine Learning | Process Simulation, Cheminformatics, Predictive Maintenance

I build Python tools that combine first-principles chemical engineering models (thermodynamics, heat transfer, stage-by-stage separation) with machine learning, optimization, and interactive web interfaces.

## Selected Projects

### 1. Surrogate-Assisted Distillation Optimization
[Code](https://github.com/emirkaanturkoglu/surrogate-distillation-opt) | [Live App](https://surrogate-distillation-opt.streamlit.app/)

- Built a 14-stage non-ideal Methanol-Water MESH distillation simulator (Wilson VLE, non-CMO enthalpy balance, Souders-Brown tray flooding) and sampled 1,200 operating points via Latin Hypercube Sampling.
- Trained Gaussian Process Regression (Matérn 5/2 ARD), LightGBM, XGBoost, and MLP surrogates; GPR reached 0.99988 mean test R² across 4 KPIs with calibrated 95% confidence intervals and a 951x batch speedup over the MESH solver.
- Coupled GPR with NSGA-II (`pymoo`) to map the energy-purity Pareto front (119 points) and re-verified every point on the rigorous MESH solver (100% convergence, 100% flooding compliance, 0.38% mean relative error on reboiler duty).

### 2. Molecular Boiling Point Prediction (QSPR / Cheminformatics)
[Code](https://github.com/emirkaanturkoglu/qspr-boiling-point) | [Live App](https://qspr-boiling-point-47v3csh54ukwiuumbf2mts.streamlit.app/)

- Curated 6,806 verified organic compounds from 12,218 initial records by auditing multi-source experimental boiling point data and removing noisy single-source entries.
- Engineered 61 RDKit 2D physicochemical descriptors and 512 count-based Morgan fingerprints; benchmarked XGBoost, LightGBM, and Random Forest against the classical Joback group contribution method.
- On unseen Bemis-Murcko scaffolds, XGBoost reached 19.28 K MAE (R² = 0.852, 100% coverage) vs. 33.31 K (R² = 0.484) for Joback, with TreeSHAP explainability and Tanimoto applicability domain checks in Streamlit.

### 3. Heat Exchanger Fouling Prediction & Maintenance Optimization
[Code](https://github.com/emirkaanturkoglu/heat-exchanger-fouling-ml) | [Live App](https://heat-exchanger-fouling-ml-xtr8qzn9xdnwqzganknvd8.streamlit.app/)

- Developed a physics-based counterflow crude oil preheat exchanger simulator using ε-NTU heat transfer and Kern-Seaton / Arrhenius fouling kinetics with realistic sensor noise over 1,200 days (16 cleaning cycles).
- Trained a leak-free XGBoost model on measurable sensor features to forecast fouling resistance (`Rf`) 14 days ahead on unseen cycles (R² = 0.985, 85.9% MAE reduction over a naive baseline).
- Linked fouling heat loss to furnace fuel cost and cleaning downtime to find the optimal 44-day cleaning interval, saving ~$23.3K/yr over the historical 74-day baseline (~$41K/yr vs. a fixed 90-day schedule).

## Tech Stack

- **Engineering & Simulation:** Python, NumPy, SciPy, RDKit, `chemicals`, `thermo`, `pymoo`
- **Machine Learning & Explainability:** scikit-learn, XGBoost, LightGBM, SHAP, Gaussian Processes
- **Deployment & Visualization:** Streamlit, Plotly, Matplotlib, Seaborn

## Contact

- GitHub: [@emirkaanturkoglu](https://github.com/emirkaanturkoglu)
- LinkedIn: [Emir Kaan Türkoğlu](https://www.linkedin.com/in/emir-kaan-türkoğlu-821677417)

<!--
**emirkaanturkoglu/emirkaanturkoglu** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
