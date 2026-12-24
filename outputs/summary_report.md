# NASA CMAPSS Signal Conditioning & Health Indicator Benchmark (FD001–FD004)
Generated with `RANDOM_STATE=42`, `RUL_CAP=130`, `MA_WINDOW=5`, `WAVELET=db4`

## 1. Dataset Overview (FD001–FD004)
| Subset | Operating_Conditions | Fault_Modes | Fault_Description | Train_Units | Train_Rows | Test_Units | Test_Rows | Train_Min_Cycles | Train_Median_Cycles | Train_Mean_Cycles | Train_Max_Cycles | Train_IQR_Cycles | Test_Min_Observed_Cycles | Test_Max_Observed_Cycles | Test_True_RUL_Min | Test_True_RUL_Median | Test_True_RUL_Max |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FD001 | 1 | 1 | HPC Degradation | 100 | 20631 | 100 | 13096 | 128 | 199.0 | 206.31 | 362 | 52.25 | 31 | 303 | 7 | 86.0 | 145 |
| FD002 | 6 | 1 | HPC Degradation | 260 | 53759 | 259 | 33991 | 128 | 199.0 | 206.77 | 378 | 56.25 | 21 | 367 | 6 | 80.0 | 194 |
| FD003 | 1 | 2 | HPC + Fan Degradation | 100 | 24720 | 100 | 16596 | 145 | 220.5 | 247.2 | 525 | 90.0 | 38 | 475 | 6 | 77.5 | 145 |
| FD004 | 6 | 2 | HPC + Fan Degradation | 249 | 61249 | 248 | 41214 | 128 | 234.0 | 245.98 | 543 | 100.0 | 19 | 486 | 6 | 88.0 | 195 |

## 2. Visplause Sensor Quality Screening Summary
- **Pruned Sensors (8):** `['s1', 's5', 's6', 's10', 's16', 's17', 's18', 's19']`
- **Retained Informative Sensors (13):** `['s2', 's3', 's4', 's7', 's8', 's9', 's11', 's12', 's13', 's14', 's15', 's20', 's21']`

### Visplause Audit (FD004 Snapshot)
| Sensor | Global_Std | Within_Regime_Std | Unique_Values | Stuck_Run_Pct | IQR_Outlier_Pct | Check_Status | Severity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| s1 | 26.436832 | 0.0 | 6 | 17.45 | 0.0 | Discrete/Regime-Fixed | Critical |
| s2 | 37.342647 | 0.479253 | 1704 | 0.14 | 0.0 | Plausible | Pass |
| s3 | 106.167598 | 6.456879 | 13558 | 0.01 | 0.0 | Plausible | Pass |
| s4 | 119.327591 | 8.860799 | 17353 | 0.01 | 0.0 | Plausible | Pass |
| s5 | 3.622872 | 0.0 | 6 | 17.45 | 0.0 | Discrete/Regime-Fixed | Critical |
| s6 | 5.444017 | 0.014807 | 46 | 13.43 | 0.0 | Plausible | Pass |
| s7 | 146.88021 | 1.902518 | 5926 | 0.12 | 0.0 | Plausible | Pass |
| s8 | 145.348243 | 0.206728 | 1038 | 1.44 | 14.92 | Heavy Outliers | Warning |
| s9 | 336.927547 | 17.600679 | 25297 | 0.02 | 0.0 | Plausible | Pass |
| s10 | 0.127681 | 0.004654 | 21 | 22.7 | 0.0 | Plausible | Pass |
| s11 | 3.243492 | 0.279424 | 737 | 0.56 | 5.06 | Heavy Outliers | Warning |
| s12 | 138.479109 | 1.784017 | 5627 | 0.14 | 0.0 | Plausible | Pass |
| s13 | 128.197859 | 0.216963 | 483 | 3.3 | 18.85 | Heavy Outliers | Warning |
| s14 | 85.670543 | 15.285537 | 15938 | 0.02 | 14.96 | Heavy Outliers | Warning |
| s15 | 0.750374 | 0.067076 | 11915 | 0.03 | 14.92 | Heavy Outliers | Warning |
| s16 | 0.004685 | 0.000647 | 2 | 56.27 | 0.0 | Discrete/Regime-Fixed | Critical |
| s17 | 27.808283 | 1.62929 | 54 | 5.35 | 0.0 | Plausible | Pass |
| s18 | 145.472491 | 0.0 | 6 | 17.45 | 14.92 | Discrete/Regime-Fixed | Critical |
| s19 | 5.369424 | 0.0 | 2 | 74.73 | 0.0 | Discrete/Regime-Fixed | Critical |
| s20 | 9.936396 | 0.166924 | 652 | 0.48 | 0.0 | Plausible | Pass |
| s21 | 5.962697 | 0.099981 | 21574 | 0.01 | 0.0 | Plausible | Pass |

## 3. Leak-Free Preprocessing & Denoising Audit
| Subset | Train_Units | Val_Units | Train_Rows | Val_Rows | Regimes_k | Extreme_IQR_Clipped_Cells_Train | Extreme_IQR_Clipped_Pct | Val_Roughness_RegimeNorm | Val_Roughness_MA5 | Val_Roughness_db4 | Noise_Reduction_MA5_Pct | Noise_Reduction_db4_Pct | Elapsed_Sec |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FD001 | 80 | 20 | 16561 | 4070 | 1 | 1260 | 0.5852 | 0.5129 | 0.1042 | 0.0349 | 79.68 | 93.2 | 0.83 |
| FD002 | 208 | 52 | 43464 | 10295 | 6 | 3183 | 0.5633 | 0.6789 | 0.138 | 0.0508 | 79.67 | 92.51 | 16.75 |
| FD003 | 80 | 20 | 20012 | 4708 | 1 | 3083 | 1.1851 | 0.3634 | 0.0755 | 0.0276 | 79.23 | 92.4 | 0.84 |
| FD004 | 199 | 50 | 49294 | 11955 | 6 | 6065 | 0.9464 | 0.5072 | 0.1031 | 0.0375 | 79.67 | 92.6 | 17.01 |

### Sliding-Window Boundary Bias Audit
| Subset | Window_Size | Test_Units_Shorter_Than_Window | Test_Units_Total | Pct_Test_Requiring_Padding | Train_Early_Cycles_Lost_Without_Padding | Train_Early_Cycles_Lost_Pct |
| --- | --- | --- | --- | --- | --- | --- |
| FD001 | 30 | 0 | 100 | 0.0 | 2320 | 14.01 |
| FD001 | 50 | 7 | 100 | 7.0 | 3920 | 23.67 |
| FD002 | 30 | 6 | 259 | 2.32 | 6032 | 13.88 |
| FD002 | 50 | 24 | 259 | 9.27 | 10192 | 23.45 |
| FD003 | 30 | 0 | 100 | 0.0 | 2320 | 11.59 |
| FD003 | 50 | 3 | 100 | 3.0 | 3920 | 19.59 |
| FD004 | 30 | 11 | 248 | 4.44 | 5771 | 11.71 |
| FD004 | 50 | 20 | 248 | 8.06 | 9751 | 19.78 |

## 4. Sensor–RUL |r| Correlation Gain (Mean Across 13 Retained Sensors)
| Subset | Raw_Abs_r | RegNorm_Abs_r | DB4_Abs_r |
| --- | --- | --- | --- |
| FD001 | 0.6519 | 0.6501 | 0.732 |
| FD002 | 0.0209 | 0.547 | 0.6996 |
| FD003 | 0.4796 | 0.4884 | 0.525 |
| FD004 | 0.0266 | 0.4531 | 0.5041 |

## 5. Coble & Hines Suitability Ablation (Out-of-Sample Validation)
| Subset | Representation | Monotonicity | Prognosability | Trendability | Total_Fitness |
| --- | --- | --- | --- | --- | --- |
| FD001 | 1_Raw_Sensors (Mean) | 0.0391 | 0.735 | 0.9724 | 1.7465 |
| FD001 | 1_Raw_Sensors (Best) | 0.0386 | 0.8652 | 0.9749 | 1.8786 |
| FD001 | 2_Regime_Norm (Mean) | 0.038 | 0.7394 | 0.972 | 1.7494 |
| FD001 | 2_Regime_Norm (Best) | 0.0386 | 0.8652 | 0.9749 | 1.8786 |
| FD001 | 3_RegNorm+MA5 (Mean) | 0.0829 | 0.7963 | 0.9697 | 1.8489 |
| FD001 | 3_RegNorm+MA5 (Best) | 0.11 | 0.9435 | 0.9775 | 2.031 |
| FD001 | 4_RegNorm+db4 (Mean) | 0.276 | 0.7744 | 0.9284 | 1.9788 |
| FD001 | 4_RegNorm+db4 (Best) | 0.3496 | 0.9181 | 0.9527 | 2.2203 |
| FD001 | 5_Composite_HI_PCA | 0.5288 | 0.9443 | 0.9336 | 2.4067 |
| FD001 | 5_Composite_HI_CH | 0.5331 | 0.958 | 0.9388 | 2.4299 |
| FD001 | 5_Composite_HI_Ridge | 0.5066 | 0.8855 | 0.9441 | 2.3362 |
| FD002 | 1_Raw_Sensors (Mean) | 0.0325 | 0.432 | 0.9719 | 1.4365 |
| FD002 | 1_Raw_Sensors (Best) | 0.0241 | 0.4836 | 0.9759 | 1.4837 |
| FD002 | 2_Regime_Norm (Mean) | 0.0359 | 0.591 | 0.9693 | 1.5963 |
| FD002 | 2_Regime_Norm (Best) | 0.0402 | 0.8967 | 0.9705 | 1.9075 |
| FD002 | 3_RegNorm+MA5 (Mean) | 0.0692 | 0.6989 | 0.9645 | 1.7327 |
| FD002 | 3_RegNorm+MA5 (Best) | 0.1034 | 0.9021 | 0.9699 | 1.9754 |
| FD002 | 4_RegNorm+db4 (Mean) | 0.1998 | 0.6635 | 0.9346 | 1.7979 |
| FD002 | 4_RegNorm+db4 (Best) | 0.3434 | 0.8945 | 0.9419 | 2.1798 |
| FD002 | 5_Composite_HI_PCA | 0.3746 | 0.8489 | 0.9398 | 2.1633 |
| FD002 | 5_Composite_HI_CH | 0.3654 | 0.8412 | 0.9424 | 2.149 |
| FD002 | 5_Composite_HI_Ridge | 0.4482 | 0.9052 | 0.9546 | 2.308 |
| FD003 | 1_Raw_Sensors (Mean) | 0.0387 | 0.5644 | 0.9684 | 1.5715 |
| FD003 | 1_Raw_Sensors (Best) | 0.0383 | 0.9235 | 0.9734 | 1.9353 |
| FD003 | 2_Regime_Norm (Mean) | 0.0363 | 0.5735 | 0.9659 | 1.5757 |
| FD003 | 2_Regime_Norm (Best) | 0.0383 | 0.9235 | 0.9748 | 1.9367 |
| FD003 | 3_RegNorm+MA5 (Mean) | 0.1072 | 0.577 | 0.9561 | 1.6403 |
| FD003 | 3_RegNorm+MA5 (Best) | 0.1168 | 0.938 | 0.9808 | 2.0355 |
| FD003 | 4_RegNorm+db4 (Mean) | 0.2993 | 0.5788 | 0.8849 | 1.763 |
| FD003 | 4_RegNorm+db4 (Best) | 0.3036 | 0.9381 | 0.9477 | 2.1894 |
| FD003 | 5_Composite_HI_PCA | 0.4467 | 0.5323 | 0.9121 | 1.891 |
| FD003 | 5_Composite_HI_CH | 0.5039 | 0.9057 | 0.9474 | 2.3569 |
| FD003 | 5_Composite_HI_Ridge | 0.3601 | 0.8916 | 0.9522 | 2.2039 |
| FD004 | 1_Raw_Sensors (Mean) | 0.0308 | 0.4234 | 0.9738 | 1.428 |
| FD004 | 1_Raw_Sensors (Best) | 0.0303 | 0.4897 | 0.9746 | 1.4945 |
| FD004 | 2_Regime_Norm (Mean) | 0.0343 | 0.4915 | 0.9719 | 1.4978 |
| FD004 | 2_Regime_Norm (Best) | 0.0393 | 0.8868 | 0.972 | 1.8982 |
| FD004 | 3_RegNorm+MA5 (Mean) | 0.0733 | 0.519 | 0.9601 | 1.5523 |
| FD004 | 3_RegNorm+MA5 (Best) | 0.0958 | 0.9175 | 0.9759 | 1.9893 |
| FD004 | 4_RegNorm+db4 (Mean) | 0.2065 | 0.5147 | 0.9087 | 1.6299 |
| FD004 | 4_RegNorm+db4 (Best) | 0.3009 | 0.9056 | 0.93 | 2.1365 |
| FD004 | 5_Composite_HI_PCA | 0.2766 | 0.461 | 0.8939 | 1.6315 |
| FD004 | 5_Composite_HI_CH | 0.3236 | 0.6657 | 0.9372 | 1.9265 |
| FD004 | 5_Composite_HI_Ridge | 0.2481 | 0.8065 | 0.9454 | 2.0 |

## 6. 2D Manifold Quality Benchmark (PCA, UMAP, t-SNE)
| Subset | Method | Eval_N | KMeans4_Silhouette | Sil_95CI_Low | Sil_95CI_High | LifeStage_Silhouette | Trustworthiness_k10 | Continuity_k10 | PCA_2D_Var_Pct | PCA_Components_90Pct | PCA_Recon_RMSE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FD001 | PCA | 8000 | 0.4485 | 0.4412 | 0.4629 | 0.0776 | 0.9875 | 0.995 | 96.81 | 2.0 | 0.1606 |
| FD001 | UMAP | 8000 | 0.4716 | 0.4644 | 0.4822 | 0.1118 | 0.9913 | 0.9938 | - | - | - |
| FD001 | t-SNE | 8000 | 0.3902 | 0.3873 | 0.4057 | 0.1132 | 0.9949 | 0.9931 | - | - | - |
| FD002 | PCA | 8001 | 0.3981 | 0.3899 | 0.4084 | 0.0806 | 0.9728 | 0.9909 | 92.57 | 2.0 | 0.2194 |
| FD002 | UMAP | 8001 | 0.4441 | 0.4368 | 0.4563 | 0.1625 | 0.9788 | 0.9889 | - | - | - |
| FD002 | t-SNE | 8001 | 0.3948 | 0.3894 | 0.4074 | 0.1428 | 0.9892 | 0.9861 | - | - | - |
| FD003 | PCA | 8000 | 0.4813 | 0.4693 | 0.4915 | -0.0018 | 0.9847 | 0.9938 | 91.17 | 2.0 | 0.2763 |
| FD003 | UMAP | 8000 | 0.5626 | 0.5629 | 0.5809 | 0.043 | 0.9933 | 0.9938 | - | - | - |
| FD003 | t-SNE | 8000 | 0.3951 | 0.3897 | 0.4101 | 0.081 | 0.9967 | 0.9948 | - | - | - |
| FD004 | PCA | 8000 | 0.4016 | 0.3911 | 0.4161 | 0.0033 | 0.9834 | 0.9933 | 90.33 | 2.0 | 0.2774 |
| FD004 | UMAP | 8000 | 0.61 | 0.6029 | 0.6198 | 0.0477 | 0.9892 | 0.9919 | - | - | - |
| FD004 | t-SNE | 8000 | 0.3995 | 0.3949 | 0.4159 | 0.0655 | 0.9942 | 0.9926 | - | - | - |

## 7. Downstream Verification Check (RUL Regression & Health-Stage Classification)
### HistGradientBoosting RUL Verification
| Subset | Feature_Set | Model | Val_RMSE | Val_MAE | Val_R2 | Test_RMSE | Test_MAE | Test_R2 | Test_NASA_Score | Test_Mean_Score_Per_Unit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FD001 | 1_Raw_14Sensors | HistGBR | 17.984 | 13.139 | 0.8288 | 18.542 | 12.982 | 0.7923 | 1349.76 | 13.498 |
| FD001 | 2_RegimeNorm_14Sensors | HistGBR | 17.969 | 13.143 | 0.8291 | 18.405 | 12.915 | 0.7954 | 1245.59 | 12.456 |
| FD001 | 3_RegNorm+db4_14Sensors | HistGBR | 17.464 | 12.246 | 0.8386 | 21.165 | 15.582 | 0.7294 | 1687.85 | 16.879 |
| FD001 | 4_RegNorm+db4+HIs (17f) | HistGBR | 17.296 | 12.153 | 0.8417 | 19.604 | 14.053 | 0.7678 | 1449.98 | 14.5 |
| FD001 | 5_PCA_2D_Latent | HistGBR | 18.314 | 12.625 | 0.8225 | 19.253 | 13.745 | 0.7761 | 1206.49 | 12.065 |
| FD001 | 6_UMAP_2D_Latent | HistGBR | 18.207 | 12.404 | 0.8246 | 20.23 | 14.848 | 0.7528 | 1410.07 | 14.101 |
| FD002 | 1_Raw_14Sensors | HistGBR | 21.165 | 15.732 | 0.7632 | 18.593 | 13.924 | 0.8234 | 3507.08 | 13.541 |
| FD002 | 2_RegimeNorm_14Sensors | HistGBR | 20.972 | 15.428 | 0.7675 | 19.107 | 14.355 | 0.8135 | 4596.69 | 17.748 |
| FD002 | 3_RegNorm+db4_14Sensors | HistGBR | 19.28 | 13.597 | 0.8035 | 18.891 | 13.62 | 0.8177 | 3643.77 | 14.069 |
| FD002 | 4_RegNorm+db4+HIs (17f) | HistGBR | 19.235 | 13.502 | 0.8044 | 18.819 | 13.398 | 0.8191 | 5189.97 | 20.039 |
| FD002 | 5_PCA_2D_Latent | HistGBR | 19.264 | 13.593 | 0.8039 | 18.912 | 13.511 | 0.8173 | 4547.05 | 17.556 |
| FD002 | 6_UMAP_2D_Latent | HistGBR | 19.768 | 14.088 | 0.7935 | 19.086 | 13.697 | 0.8139 | 3379.77 | 13.049 |
| FD003 | 1_Raw_14Sensors | HistGBR | 17.361 | 11.628 | 0.8361 | 22.5 | 16.107 | 0.6846 | 4858.23 | 48.582 |
| FD003 | 2_RegimeNorm_14Sensors | HistGBR | 17.406 | 11.658 | 0.8352 | 22.7 | 16.333 | 0.679 | 4770.37 | 47.704 |
| FD003 | 3_RegNorm+db4_14Sensors | HistGBR | 17.561 | 11.665 | 0.8323 | 21.45 | 15.334 | 0.7134 | 3675.88 | 36.759 |
| FD003 | 4_RegNorm+db4+HIs (17f) | HistGBR | 17.78 | 11.694 | 0.8281 | 21.457 | 15.603 | 0.7132 | 2485.63 | 24.856 |
| FD003 | 5_PCA_2D_Latent | HistGBR | 16.776 | 11.084 | 0.8469 | 21.675 | 15.025 | 0.7073 | 3055.38 | 30.554 |
| FD003 | 6_UMAP_2D_Latent | HistGBR | 17.831 | 11.876 | 0.8271 | 21.341 | 14.823 | 0.7163 | 3833.49 | 38.335 |
| FD004 | 1_Raw_14Sensors | HistGBR | 22.065 | 15.91 | 0.734 | 21.365 | 15.995 | 0.7684 | 3864.5 | 15.583 |
| FD004 | 2_RegimeNorm_14Sensors | HistGBR | 22.026 | 15.685 | 0.7349 | 21.496 | 16.026 | 0.7656 | 5438.02 | 21.927 |
| FD004 | 3_RegNorm+db4_14Sensors | HistGBR | 20.64 | 14.534 | 0.7672 | 21.859 | 16.144 | 0.7576 | 4331.04 | 17.464 |
| FD004 | 4_RegNorm+db4+HIs (17f) | HistGBR | 20.716 | 14.541 | 0.7655 | 22.302 | 16.365 | 0.7477 | 4525.65 | 18.249 |
| FD004 | 5_PCA_2D_Latent | HistGBR | 20.885 | 14.865 | 0.7616 | 22.534 | 16.678 | 0.7424 | 4104.47 | 16.55 |
| FD004 | 6_UMAP_2D_Latent | HistGBR | 21.193 | 14.907 | 0.7546 | 21.934 | 16.163 | 0.756 | 4647.08 | 18.738 |

### Ridge Regression RUL Verification
| Subset | Feature_Set | Model | Val_RMSE | Val_MAE | Val_R2 | Test_RMSE | Test_MAE | Test_R2 | Test_NASA_Score | Test_Mean_Score_Per_Unit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FD001 | 1_Raw_14Sensors | Ridge | 21.002 | 16.04 | 0.7666 | 21.265 | 16.92 | 0.7268 | 1488.26 | 14.883 |
| FD001 | 2_RegimeNorm_14Sensors | Ridge | 20.506 | 15.569 | 0.7775 | 21.082 | 16.507 | 0.7315 | 1708.26 | 17.083 |
| FD001 | 3_RegNorm+db4_14Sensors | Ridge | 19.703 | 14.897 | 0.7945 | 21.951 | 17.048 | 0.7089 | 1866.84 | 18.668 |
| FD001 | 4_RegNorm+db4+HIs (17f) | Ridge | 19.703 | 14.897 | 0.7945 | 21.952 | 17.048 | 0.7089 | 1867.27 | 18.673 |
| FD001 | 5_PCA_2D_Latent | Ridge | 19.812 | 14.989 | 0.7923 | 21.458 | 16.792 | 0.7218 | 1682.89 | 16.829 |
| FD001 | 6_UMAP_2D_Latent | Ridge | 18.919 | 14.398 | 0.8106 | 21.128 | 15.996 | 0.7303 | 1566.41 | 15.664 |
| FD002 | 1_Raw_14Sensors | Ridge | 24.094 | 19.035 | 0.6932 | 22.864 | 18.594 | 0.733 | 3374.26 | 13.028 |
| FD002 | 2_RegimeNorm_14Sensors | Ridge | 21.86 | 16.923 | 0.7474 | 21.947 | 17.591 | 0.754 | 3566.78 | 13.771 |
| FD002 | 3_RegNorm+db4_14Sensors | Ridge | 20.055 | 15.414 | 0.7874 | 20.933 | 16.621 | 0.7762 | 2687.88 | 10.378 |
| FD002 | 4_RegNorm+db4+HIs (17f) | Ridge | 20.055 | 15.414 | 0.7874 | 20.933 | 16.621 | 0.7762 | 2687.93 | 10.378 |
| FD002 | 5_PCA_2D_Latent | Ridge | 20.251 | 15.585 | 0.7832 | 21.722 | 16.922 | 0.759 | 3447.67 | 13.311 |
| FD002 | 6_UMAP_2D_Latent | Ridge | 20.768 | 15.542 | 0.772 | 21.374 | 16.704 | 0.7666 | 3039.69 | 11.736 |
| FD003 | 1_Raw_14Sensors | Ridge | 21.556 | 15.989 | 0.7473 | 22.324 | 17.552 | 0.6896 | 2971.65 | 29.716 |
| FD003 | 2_RegimeNorm_14Sensors | Ridge | 21.387 | 15.752 | 0.7512 | 22.124 | 17.321 | 0.6951 | 2914.17 | 29.142 |
| FD003 | 3_RegNorm+db4_14Sensors | Ridge | 19.844 | 14.337 | 0.7858 | 21.785 | 16.717 | 0.7044 | 2537.05 | 25.371 |
| FD003 | 4_RegNorm+db4+HIs (17f) | Ridge | 19.844 | 14.337 | 0.7858 | 21.786 | 16.718 | 0.7043 | 2537.46 | 25.375 |
| FD003 | 5_PCA_2D_Latent | Ridge | 21.347 | 15.786 | 0.7521 | 21.932 | 16.932 | 0.7004 | 2876.86 | 28.769 |
| FD003 | 6_UMAP_2D_Latent | Ridge | 28.572 | 22.323 | 0.556 | 26.19 | 21.205 | 0.5727 | 3396.64 | 33.966 |
| FD004 | 1_Raw_14Sensors | Ridge | 31.952 | 25.922 | 0.4421 | 35.962 | 29.351 | 0.344 | 41264.04 | 166.387 |
| FD004 | 2_RegimeNorm_14Sensors | Ridge | 25.627 | 20.175 | 0.6411 | 27.141 | 22.102 | 0.6263 | 7390.51 | 29.8 |
| FD004 | 3_RegNorm+db4_14Sensors | Ridge | 23.336 | 18.132 | 0.7024 | 26.136 | 21.208 | 0.6535 | 5598.4 | 22.574 |
| FD004 | 4_RegNorm+db4+HIs (17f) | Ridge | 23.336 | 18.132 | 0.7024 | 26.136 | 21.209 | 0.6535 | 5599.82 | 22.58 |
| FD004 | 5_PCA_2D_Latent | Ridge | 25.381 | 20.165 | 0.648 | 27.175 | 21.805 | 0.6254 | 12754.71 | 51.43 |
| FD004 | 6_UMAP_2D_Latent | Ridge | 29.713 | 24.222 | 0.5176 | 30.729 | 25.552 | 0.521 | 11512.12 | 46.42 |

### 3-Class Health-Stage Classification
| Subset | Feature_Set | Val_Accuracy | Val_Macro_F1 |
| --- | --- | --- | --- |
| FD001 | 1_Raw_14Sensors | 0.8543 | 0.821 |
| FD001 | 2_RegimeNorm_14Sensors | 0.8538 | 0.8202 |
| FD001 | 3_RegNorm+db4_14Sensors | 0.8681 | 0.8432 |
| FD001 | 4_RegNorm+db4+HIs (17f) | 0.8624 | 0.836 |
| FD002 | 1_Raw_14Sensors | 0.8178 | 0.7767 |
| FD002 | 2_RegimeNorm_14Sensors | 0.8154 | 0.7745 |
| FD002 | 3_RegNorm+db4_14Sensors | 0.8289 | 0.7949 |
| FD002 | 4_RegNorm+db4+HIs (17f) | 0.8269 | 0.792 |
| FD003 | 1_Raw_14Sensors | 0.8791 | 0.8333 |
| FD003 | 2_RegimeNorm_14Sensors | 0.88 | 0.8343 |
| FD003 | 3_RegNorm+db4_14Sensors | 0.8605 | 0.8194 |
| FD003 | 4_RegNorm+db4+HIs (17f) | 0.8543 | 0.8126 |
| FD004 | 1_Raw_14Sensors | 0.8263 | 0.7605 |
| FD004 | 2_RegimeNorm_14Sensors | 0.8268 | 0.7627 |
| FD004 | 3_RegNorm+db4_14Sensors | 0.8343 | 0.7739 |
| FD004 | 4_RegNorm+db4+HIs (17f) | 0.8334 | 0.7777 |
