# Turbofan Predictive Maintenance: Leak-Free Signal Conditioning, Health Indicators & Visual Analytics

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pourush5/turbofan-pdm-signal-analytics/blob/main/notebooks/cmapss_signal_conditioning_and_hi_pipeline.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.3%2B-orange)
![License](https://img.shields.io/badge/License-MIT-green)

A reproducible, **leakage-free data engineering, signal conditioning, Health Indicator (HI) construction, and exploratory visual analytics** framework across all four **NASA CMAPSS** turbofan engine run-to-failure benchmarks (**FD001–FD004** — **265,256 flight cycles** spanning **709 training** and **707 right-censored test engines**).

Rather than feeding raw, noisy, multi-regime sensor streams straight into opaque sequence models, this project quantitatively and visually verifies signal quality, operating-regime disentanglement, composite Health Indicator suitability, and latent manifold geometry **prior to predictive modeling**.

---

## Key Outcomes at a Glance

| Metric / Capability | Baseline (Raw) | Conditioned Pipeline (`Regime-Norm + db4 + HIs`) | Net Impact |
| :--- | :--- | :--- | :--- |
| **Sensor Quality Screening (*Visplause*)** | 21 raw channels | **13 continuous channels** (`s1,s5,s6,s10,s16,s17,s18,s19` pruned) | Eliminates zero-within-regime traps & integer-step artifacts |
| **Operating-Regime Clustering (`FD002`/`FD004`)** | Sawtooth flight jumps | `KMeans(k=6)` (`Silhouette = 0.9970 / 0.9971`) | Decouples flight envelope from physical wear |
| **Cycle-to-Cycle Noise (`db4` DWT)** | High-frequency jitter | `0.0276–0.0508` validation roughness | **92.4%–93.2%** noise reduction (vs. `79.2%–79.7%` MA-5) |
| **Mean Sensor–RUL Correlation `\|r\|`** | `0.0209` (`FD002`), `0.0266` (`FD004`) | `0.6996` (`FD002`), `0.5041` (`FD004`) | **33×** (`FD002`) & **19×** (`FD004`) recovery |
| **Out-of-Sample HI Monotonicity (Coble–Hines)** | `0.0308–0.0391` | `0.3236–0.5331` (`HI_CH` / `HI_Ridge`) | **10×–14×** gain; Total Fitness up to **2.4299** |
| **Intrinsic Latent Dimensionality (PCA)** | ~6 components (raw literature) | **2 components** (`90.3%–96.8%` variance) | Captures >90% degradation physics in 2D |
| **Downstream Safety Risk (`NASA Score`)** | `41,264` (`FD004` Ridge) / `4,858` (`FD003` HistGBR) | `5,598` (`FD004` Ridge) / `2,486` (`FD003` HistGBR) | **−86.4%** (`FD004` linear) & **−48.8%** (`FD003` HistGBR) |

---

## Pipeline Architecture

```mermaid
flowchart LR
    A["Raw CMAPSS Telemetry\n(FD001–FD004, 21 Sensors + 3 Op Settings)"] --> B["Visplause Plausibility Audit\n(Missing, Flatline, Regime-Fixed, Stuck-Run, IQR)"]
    B --> C["Unit-Grouped 80/20 Split\n(GroupShuffleSplit — Zero Engine Leakage)"]
    C --> D["KMeans (k=6) Regime Clustering\n& Train-Only 3.0×IQR + Z-Score Norm"]
    D --> E["Per-Unit Signal Denoising\n(Causal MA-5 vs. db4 DWT Soft-Threshold)"]
    E --> F["Composite Health Indicators\n(HI_PCA, HI_CH, HI_Ridge) + Coble-Hines Validation"]
    E --> G["2D/3D Manifold Benchmarking\n(PCA, UMAP, t-SNE: Silhouette, Trustworthiness, Continuity)"]
    F --> H["Downstream Verification\n(Ridge, HistGBR RUL & 3-Class Health Stage)"]
```

---

## Diagnostic Visual Gallery

### 1. *Visplause*-Style Automated Sensor Plausibility Audit
Screens all 21 channels across `FD001`–`FD004`. On `FD002` and `FD004`, channels `s1`, `s5`, `s18`, and `s19` exhibit large global standard deviations (`3.62–145.47`) that fool naive global variance filters, yet have **`0.0` within-regime standard deviation** (pure discrete flight-regime switches). Meanwhile `s17` shows integer quantization (`12–13` discrete steps, `~30%` stuck runs on `FD001`/`FD003`), leaving **13 strictly continuous degradation sensors**.

![Visplause Quality Matrix](outputs/figures/fig01_visplause_quality_matrix.png)

### 2. Multi-Regime De-Sawtoothing & Wavelet Signal Conditioning
Train-only `KMeans(k=6)` regime clustering + within-regime Z-score normalization removes abrupt altitude/Mach/TRA jumps (`fig04a`), and per-unit `db4` DWT soft-thresholding suppresses `92.4%–93.2%` of cycle-to-cycle noise while preserving degradation knees (`fig05`).

![Pre/Post Regime Normalization](outputs/figures/fig04a_pre_post_regime_normalization.png)

### 3. Quantitative Feature Suitability Validation (Coble & Hines, 2009)
Out-of-sample evaluation across validation engines proves that `db4` conditioning and composite Health Indicator fusion elevate Monotonicity **10×–14×** and Total Suitability Fitness (`Monotonicity + Prognosability + Trendability`) up to **`2.4299`** (`FD001`) and **`2.3569`** (`FD003`).

![Coble-Hines Suitability Comparison](outputs/figures/fig07_coble_hines_suitability_comparison.png)

### 4. Latent Manifold Geometry & Dual-Fault Bifurcation (`PCA` vs. `UMAP` vs. `t-SNE`)
Single-fault subsets (`FD001`, `FD002`) trace a single continuous degradation ribbon, whereas dual-fault subsets (`FD003`, `FD004` — HPC + Fan) visibly bifurcate into **two distinct failure branches** (`UMAP KMeans k=4 Silhouette = 0.6100` `[0.6029, 0.6198]` on `FD004`).

![2D Manifold Comparison](outputs/figures/fig09_2d_manifold_pca_umap_tsne.png)

---

## Key Technical Findings

1. **Dual-Fault Trend Cancellation (`FD003` & `FD004`):** Airflow and coolant bleed sensors (`s15`, `s20`, `s21`) correlate strongly with RUL under single-fault HPC degradation (`|r| = 0.750–0.830` on `FD001`/`FD002`), yet collapse to `|r| = 0.008–0.059` on `FD003`/`FD004` because competing HPC vs. Fan faults shift those channels in opposite directions.
2. **2D Intrinsic Manifold Post-Denoising:** Conditioning + `db4` denoising compresses **90.33%–96.81%** of fleet variance into just **2 principal components** across all four subsets, allowing a 2D PCA representation to match raw 13-sensor `HistGBR` validation RMSE (`19.26` vs. `21.17` on `FD002`; `16.78` vs. `17.36` on `FD003`).
3. **Right-Boundary Endpoint Caveat on Truncated Test Tails:** Symmetric-extension `db4` improves full-sequence validation RMSE (`17.97 → 17.46` on `FD001`, `20.97 → 19.28` on `FD002`, `22.03 → 20.64` on `FD004`) and 3-Class Health-Stage Macro-F1 (`0.8432` on `FD001`), but introduces mild endpoint smoothing bias on short right-censored test tails—motivating causal filtering at live deployment boundaries.

---

## Repository Contents

* [`notebooks/cmapss_signal_conditioning_and_hi_pipeline.ipynb`](notebooks/cmapss_signal_conditioning_and_hi_pipeline.ipynb) — Complete, self-contained Google Colab / Jupyter pipeline (auto-downloads NASA CMAPSS via `kagglehub` or public mirrors).
* [`outputs/summary_report.md`](outputs/summary_report.md) & [`outputs/metrics_report.json`](outputs/metrics_report.json) — Complete cross-subset benchmark tables and configuration metadata.
* [`outputs/figures/`](outputs/figures) — All 12 publication-grade diagnostic figures (300 DPI PNG).
* [`outputs/tables/`](outputs/tables) — All 14 quantitative CSV tables (dataset overview, *Visplause* audit, boundary-bias audit, regime silhouette sweep, Coble–Hines ablation, manifold benchmarks, PCA loadings, and downstream RUL/classification results).
* [`requirements.txt`](requirements.txt) — Python dependencies.

---

## Quickstart

### Option 1: Google Colab (Zero Local Setup)
Click the **Open in Colab** badge above and select **Runtime → Run all** (runs on a standard CPU runtime in ~2–4 minutes; automatically fetches `FD001`–`FD004` and packages all figures/tables).

### Option 2: Local Python Environment
```bash
git clone https://github.com/pourush5/turbofan-pdm-signal-analytics.git
cd turbofan-pdm-signal-analytics
pip install -r requirements.txt
jupyter notebook notebooks/cmapss_signal_conditioning_and_hi_pipeline.ipynb
```

---

## License
Distributed under the [MIT License](LICENSE).
