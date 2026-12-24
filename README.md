# Battery Cycling Quality Analytics

A DMAIC Six Sigma pipeline for battery cycling data — validated on NASA PCoE lithium-ion cycling, with methodology designed to transfer to long-duration iron-air storage quality control.

**Author:** Bhargava Sriram P · BITS Pilani Hyderabad (ME, Aug 2027) · Six Sigma Yellow Belt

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

Define: DMAIC Project Charter, Critical-to-Quality (CTQ) Tree, SIPOC diagram.

Measure: Parse NASA's nested MATLAB struct into tidy long-format Parquet. Visualize discharge voltage curves across cell life. Compute per-cycle capacity two ways (NASA-reported vs. first-principles trapezoidal integration) and validate agreement to under 1% via Measurement System Analysis (Type-1 Gauge Study + Bland-Altman).

Analyze: Fit linear and exponential degradation models per cell; predict Remaining Useful Life. Build Statistical Process Control charts (I-MR individuals and X-bar/R subgroups) with baseline control limits from early-life cycles and all 4 Western Electric rules. Run Pareto on cycle-decile fade contribution, 6M Fishbone diagram as 8D-style root-cause analysis, and one-way ANOVA (Shapiro-Wilk, Levene, Tukey HSD) on cell-to-cell fade-rate differences.

Improve: 2² factorial Design of Experiments on temperature × cutoff voltage, with main-effects, interaction plot, and effects table.

Control: Process Capability study (Cp, Cpk, Ppk), Weibull reliability modeling (β = 3.15, η = 343.8 cycles; derives MTTF, B10, B50), and an AIAG-style Control Plan with a 5-row Reaction Plan matrix covering trigger → containment → root-cause path → escalation owner.



Status: Complete. All five DMAIC phases shipped end-to-end across 13 notebooks and 8 PDF reports on NASA PCoE cells B0005, B0006, B0007, and B0018.
