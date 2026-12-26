# Statistical Modeling and Causal Inference in Health, Volume 2: companion notebooks

*Bayesian Methods, Regression, Survival, Meta-Analysis, Missing Data, and Causation.* Part of the work **Data Science and Artificial Intelligence in Health**.

Companion notebooks to the book, one per chapter (English edition). They **do not reproduce the book**: definitions, derivations, and explanations stay in the book. Each notebook runs from the first cell to the last and has two parts:

- **Part A. The case**: the chapter's single case, with the calculations and, in some chapters, figures; the book's figures are in the book.
- **Part B. Exercise solutions**: the code and the written solution for each chapter exercise (statements are in the book).

All data are **synthetic**; no real patients appear. Each chapter is self-contained and reads only its own data.

## Chapters

| Chapter | Case | Notebook | Page |
|---|---|---|---|
| 1. Bayesian Inference: Prior, Likelihood, and Posterior | Pharmacy and therapeutics committee: a reduced-dose anticoagulant protocol for adults 75 or older, 80 patients and the register of another hospital on the same protocol, 400 patients | `chapters/ch01/ch01_bayesian_inference_en.ipynb` | `docs/ch01_en.html` |
| 2. Bayesian Models and Computation | Rehabilitation unit: early mobilization versus usual care after hip fracture surgery, 120 patients, a grid and a Metropolis sampler | `chapters/ch02/ch02_bayesian_models_computation_en.ipynb` | `docs/ch02_en.html` |
| 3. Simple and Multiple Linear Regression | Bone health clinic: lumbar spine BMD in 360 postmenopausal women by age, body mass index, smoking, and activity | `chapters/ch03/ch03_linear_regression_en.ipynb` | `docs/ch03_en.html` |
| 4. Regression Diagnostics, Interaction, and Variable Selection | Lipid clinic: serum triglycerides in 421 adults, residual diagnostics, the log scale, a squared term, an interaction, robust standard errors, and variable selection | `chapters/ch04/ch04_regression_diagnostics_en.ipynb` | `docs/ch04_en.html` |
| 5. Logistic Regression | Hospital: 30-day readmission after a COPD exacerbation in 1,400 patients, maximum likelihood, odds ratios, non-collapsibility, calibration in a new year, separation, and case-control sampling | `chapters/ch05/ch05_logistic_regression_en.ipynb` | `docs/ch05_en.html` |
| 6. Ordinal, Multinomial, and Count Regression | Stroke rehabilitation unit: Rankin score, discharge destination, and falls in 900 patients, proportional-odds, multinomial, Poisson, and negative binomial models | `chapters/ch06/ch06_ordinal_count_regression_en.ipynb` | `docs/ch06_en.html` |
| 7. Survival Analysis: Kaplan-Meier and the Log-Rank Test | Nephrotic syndrome: time to first relapse in 260 children, 8 against 12 weeks of prednisolone, censoring, Kaplan-Meier, restricted mean, log-rank | `chapters/ch07/ch07_survival_km_logrank_en.ipynb` | `docs/ch07_en.html` |
| 8. The Cox Proportional-Hazards Model | Central venous catheters in children: time to first infection in 600 catheters, Cox model, Schoenfeld residuals, Weibull, competing risks, immortal time bias | `chapters/ch08/ch08_cox_proportional_hazards_en.ipynb` | `docs/ch08_en.html` |
| 9. Recurrent Events, Frailty, and Restricted Mean Survival Time | Heart failure outpatients, telemonitoring against usual care: mean cumulative function, Andersen-Gill, PWP and WLW, frailty, restricted mean survival time | `chapters/ch09/ch09_recurrent_events_frailty_rmst_en.ipynb` | `docs/ch09_en.html` |
| 10. Multilevel and Clustered Data | Diabetes program in 30 primary care clinics: intraclass correlation, design effect, random-intercept and random-slope models, GEE, cluster-randomized trial | `chapters/ch10/ch10_multilevel_clustered_data_en.ipynb` | `docs/ch10_en.html` |
| 11. Longitudinal Data: Repeated Measures, Mixed Models, and Dropout | Children with asthma, FEV1 at nine visits: covariance structures, MMRM, growth curves, GEE, dropout sensitivity | `chapters/ch11/ch11_longitudinal_data_mixed_models_en.ipynb` | `docs/ch11_en.html` |
| 12. Systematic Reviews and Meta-Analysis | 24 randomized trials of probiotics against antibiotic-associated diarrhea: pooling, heterogeneity, prediction interval, meta-regression, publication bias, rare outcomes | `chapters/ch12/ch12_systematic_reviews_meta_analysis_en.ipynb` | `docs/ch12_en.html` |
| 13. Missing Data Done Right | CKD cohort with 35% missing urinary ACR: mechanisms, complete cases, single and multiple imputation, Rubin's rules, chained equations, sensitivity analysis | `chapters/ch13/ch13_missing_data_en.ipynb` | `docs/ch13_en.html` |
| 14. Complex Surveys and Weighting | Child-vaccination survey: design and nonresponse weights, calibration, linearization, replicate weights, design effects, domains, weighted regression, repeated sampling | `chapters/ch14/ch14_complex_surveys_weighting_en.ipynb` | `docs/ch14_en.html` |
| 15. Confounding and Causal Diagrams | Pneumonia cohort with known truth: counterfactual outcomes, causal diagrams, stratification, g-formula, mediators and colliders, effect modification, E-value | `chapters/ch15/ch15_confounding_causal_diagrams_en.ipynb` | `docs/ch15_en.html` |
| 16. Propensity Scores and Difference-in-Differences | Group prenatal care program and birth weight with known truth: propensity score, matching, weighting, doubly robust, overlap, difference-in-differences with event study | `chapters/ch16/ch16_propensity_scores_did_en.ipynb` | `docs/ch16_en.html` |
| 17. Instrumental Variables, Mediation, and Time-Varying Treatment | Hypertension reminder trial: instruments, weak instruments, mediation, marginal structural models, g-formula | `chapters/ch17/ch17_iv_mediation_g_methods_en.ipynb` | `docs/ch17_en.html` |
| 18. Time Series, Surveillance, and Forecasting | Weekly ED visits for ILI: decomposition, negative binomial regression, forecasting and evaluation, interrupted time series, threshold, CUSUM and EWMA surveillance | `chapters/ch18/ch18_time_series_surveillance_forecasting_en.ipynb` | `docs/ch18_en.html` |

More chapters will be listed here as they are closed.

## Layout

```
chapters/chNN/   notebook, data/, generate_data.py, solutions in .tex (everything the chapter needs)
docs/            HTML pages (index.html + one page per chapter), ready for GitHub Pages
tools/           notebook and site builders
tests/           checks of the numbers quoted in the text against the data
```
