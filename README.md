# Parametric Tear-Uncertainty Hemodynamics in Type B Aortic Dissection (Peer-Review Dataset Archive)

Companion peer-review data repository for the manuscript:

> **Five-Dimensional Geometry-Boundary Parameterization, Surrogate Sensitivity Decoupling, and Polarity Reliability in Type B Aortic Dissection**  
> Prepared for submission to *Structural and Multidisciplinary Optimization*

## Pre-Acceptance Public Release (Processed Datasets Only)

To support transparent peer review and independent verification of all reported statistical, surrogate, sensitivity, verification, and generalization metrics prior to full software release, this archive provides the four sanitized, machine-readable processed datasets under `data/`:

| File | Contents | Corresponding Manuscript Tables & Figures |
|---|---|---|
| `data/lhs_64_results.csv` | 64-case five-dimensional Latin hypercube parameter combinations, cross-sectional tear-area measurements, and converged URANS hemodynamic responses | Table 1, Table 3, Fig. 3, Fig. 5 |
| `data/surrogate_uq_summary.json` | Five-fold cross-validated Matérn-5/2 Gaussian process regression metrics, classification ROC-AUC, holdout metrics, Saltelli-Sobol variance indices (100 bootstrap replicates), and 2D reliability zone shares across ±1.0, ±1.5, and ±2.0 mm error tiers | Table 3, Table 4, Fig. 3, Fig. 5 |
| `data/vv40_verification_summary.json` | Nine-configuration watertight SDF geometry checks, 0D Windkessel ODE benchmark error, three-mesh Roache GCI metrics, and three-phantom catheter pressure comparisons | Table 2, Fig. 1, Fig. 2 |
| `data/external_and_holdout_summary.json` | Seven canonical holdout runs and eight independent external patient and longitudinal remodeling simulations (`0160_H_AO_AOD` and `0246_H_AO_AOD_post64m`) | Table 4, Fig. 6 |

### Independent Verification Without Rerunning 3D CFD

Readers and reviewers can directly verify every reported surrogate, sensitivity, and classification metric—and independently re-fit five-fold Matérn-5/2 Gaussian process models, `N_base = 4096` Saltelli-Sobol variance decompositions (`scikit-learn` / `SALib`), scalar-ratio misclassification checks (`9/64` at `A_ex/A_en = 0.61`), and 2D `(A_en, A_ex)` reliability boundaries—directly from `data/lhs_64_results.csv` following the specification in Section 2.5 of the manuscript without installing OpenFOAM or rerunning three-dimensional flow simulations.

## Upstream Public Geometry Sources

All baseline geometries originate from publicly accessible community benchmarks:

- **Stanford `TBADFlow` Experimental Phantoms**: Zimmermann et al., Stanford Digital Repository (`https://doi.org/10.25740/tz375fg1985`).
- **Clinical Patient Vascular Anatomies**: Vascular Model Repository (`VMR` cases `0160_H_AO_AOD` and `0246_H_AO_AOD_post64m`).

## Full Public Code Release Upon Acceptance

The complete end-to-end codebase—comprising the watertight four-dimensional signed-distance-field geometry morpher, custom OpenFOAM Windkessel boundary condition source (`libwindkesselBC`), automated URANS batch drivers, uncertainty quantification and reliability pipeline, and figure/table scripts—will be publicly released in this repository and archived with a permanent Zenodo DOI snapshot upon manuscript acceptance, and can be provided privately to editors and reviewers upon request during peer review.

## License

See [LICENSE](LICENSE) for the material released by the study authors in this repository. The upstream benchmark datasets remain subject to the terms of their original repositories.
