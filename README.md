# Battery Cycling Quality Analytics

A DMAIC Six Sigma pipeline for battery cycling data — validated on NASA PCoE lithium-ion cycling, with methodology designed to transfer to long-duration iron-air storage quality control.

**Author:** Bhargava Sriram P · BITS Pilani Hyderabad (ME, Aug 2027) · Six Sigma Green Belt
**Target roles:** Quality Engineer I & Battery Engineer I, battery manufacturing

---

## Project status

| DMAIC Phase | Deliverable | Notebook | Report |
|-------------|-------------|----------|--------|
| Define | Project Charter, CTQ Tree, SIPOC | [00](notebooks/00_dmaic_charter.ipynb) | [Charter PDF](docs/00_charter.pdf) |
| Measure | NASA .mat parse → long-format Parquet | [01](notebooks/01_load_mat.ipynb) · [02](notebooks/02_parse_struct.ipynb) | — |
| Measure | Discharge voltage curves (B0005 life) | [03](notebooks/03_discharge_overlay.ipynb) | — |
| Measure | Per-cycle capacity via trapezoidal integration + fade curves | [04](notebooks/04_capacity_fade.ipynb) | — |
| Measure | Linear + exponential fade model fits + RUL predictions | [05](notebooks/05_decay_fits.ipynb) | — |
| Measure | **MSA — Type 1 Gauge Study + Bland-Altman** | [02b](notebooks/02b_msa.ipynb) | [MSA PDF](docs/02b_msa_report.pdf) |
| Analyze | **SPC — I-MR + X-bar/R + Western Electric Rules** | [06](notebooks/06_spc.ipynb) | [SPC PDF](docs/06_spc_report.pdf) |
| Analyze | **Pareto + Fishbone (6M, 8D-style RCA)** | [07](notebooks/07_pareto_fishbone.ipynb) | [Pareto PDF](docs/07_pareto_fishbone_report.pdf) |
| Analyze | **ANOVA (Shapiro-Wilk, Levene, Tukey HSD)** | [08](notebooks/08_anova.ipynb) | [ANOVA PDF](docs/08_anova_report.pdf) |
| Improve | **2² Design of Experiments (temp × cutoff V)** | [09](notebooks/09_doe.ipynb) | [DoE PDF](docs/09_doe_report.pdf) |
| Control | **Process Capability (Cp, Cpk, Ppk)** | [10](notebooks/10_cp_cpk.ipynb) | [Cpk PDF](docs/10_cpk_report.pdf) |
| Control | **Weibull reliability (β=3.15, η=343.8, B10)** | [11](notebooks/11_weibull.ipynb) | [Weibull PDF](docs/11_weibull_report.pdf) |
| Control | **AIAG Control Plan + Reaction Plan matrix** | [12](notebooks/12_control_plan.ipynb) | [Control Plan PDF](docs/12_control_plan_report.pdf) |

### SPC I-MR control charts (all 4 cells, baseline cycles 1–30)

![I-MR control charts](outputs/charts/06_spc_imr_all_cells.png)

---

## What this project does

Takes raw cell-cycling data from the [NASA PCoE Battery Prognostics Dataset](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) and runs it through a Six Sigma Quality Engineering pipeline:

1. **Define** — DMAIC Project Charter, Critical-to-Quality (CTQ) Tree, SIPOC diagram.
2. **Measure** — Parse NASA's nested MATLAB struct into tidy long-format Parquet. Visualize discharge voltage curves across cell life. Compute per-cycle capacity two ways (NASA-reported vs. first-principles integration) and validate agreement to under 1% via Measurement System Analysis.
3. **Analyze** — Fit linear and exponential degradation models per cell; predict Remaining Useful Life. Build Statistical Process Control charts (I-MR individuals and X-bar/R subgroups) with baseline control limits computed from early-life cycles and all 4 Western Electric rules applied.

**Current status:** Define, Measure, and the SPC stage of Analyze are complete. Pareto/Fishbone, ANOVA, Design of Experiments, Cp/Cpk capability, Weibull reliability, and control plan are the remaining phases, scheduled through January 2027.
