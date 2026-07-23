# Multimodal Brain Imaging: T1w, [18F]FDG-PET, and rs-fMRI Integration

**Context:** Imaging for Neuroscience course project.

## 🎯 Objective
This project implements a complete pipeline for the pre-processing and quantification of T1-weighted (T1w), [18F]FDG-PET, and resting-state fMRI (rs-fMRI) data. The main clinical research question is to investigate whether brain functional organization and network topology relate to metabolic burden. Specifically, we analyzed if functional hubs and highly connected regions exhibit higher glucose metabolism (SUVr).

## 🛠️ Methodology & Pipeline

### 1. T1w Anatomical Processing
- **Segmentation:** Automatic brain tissue segmentation and bias field correction into Cerebrospinal Fluid (CSF), Grey Matter (GM), and White Matter (WM) Partial Volume Estimation (PVE) maps using **FSL FAST**.
- **Thresholding:** Applied specific probability thresholds (0.6 for CSF; 0.4 for GM and WM) to generate anatomically precise binary masks for downstream spatial coregistration.

### 2. [18F]FDG-PET Processing
- **Motion Correction:** Rigid-body motion correction using **FSL MCFLIRT**.
- **Coregistration:** Spatial alignment of the PET reference volume to the T1w space via **FSL FLIRT** (rigid transformation, 6 DOF).
- **Metabolic Quantification:** Computed the Standardized Uptake Value ratio (**SUVr**) over a stabilized late-phase window (25-35 minutes) to ensure independence from blood flow, utilizing the cerebellum as the reference region.

### 3. rs-fMRI Processing & Connectomics
- **Motion Quality Control:** Computed Framewise Displacement (FD) using the Power et al. (2012) formulation, ensuring optimal data quality with 0% of volumes exceeding the 0.5 mm threshold.
- **Nuisance Regression:** Applied a Generalized Linear Model (GLM) to regress out 22 confounding factors (motion parameters, derivatives, and CSF/WM principal components extracted via PCA) restricted to the GM mask.
- **Temporal Filtering:** Employed a 3rd-order Butterworth high-pass filter (1/128 Hz cutoff) to eliminate slow scanner drifts while preserving spontaneous BOLD fluctuations.
- **Functional Connectivity (FC):** Computed static FC matrices via Pearson correlation across 100 cortical ROIs (Schaefer atlas), stabilized with Fisher z-transformation, and thresholded using False Discovery Rate (FDR) correction.
- **Graph Theory:** Extracted network centrality metrics (**Node Degree** and **Node Strength**).
- **Functional Gradients:** Performed non-linear manifold learning (Laplacian Eigenmaps with Gaussian kernel) via the **BrainSpace toolbox** to project connectivity profiles into a low-dimensional functional gradient space.

### 4. Multimodal Integration
- Evaluated the relationship between regional FDG-PET SUVr values and rs-fMRI-derived centrality metrics and functional gradients using Spearman correlation.

## 📊 Results
- **Functional Hubs vs. Metabolism:** No significant correlation was observed between SUVr and Node Degree (p=0.732) or Node Strength (p=0.902), suggesting that highly connected regions do not necessarily show higher glucose metabolism.
- **Metabolism along Functional Gradients:** A moderate, significant negative association was found between SUVr and Gradient 1 (p<0.001). This indicates that glucose metabolism variability is related to the principal axis of cortical functional organization (the transition from unimodal sensory-motor regions to transmodal association areas) rather than strictly graph-based hubness.

## 📁 Repository Structure
- `code/MAIN_FSL.sh`: Bash script containing the FSL processing commands for structural and functional images.
- `code/MAIN_MATLAB.m`: MATLAB script for signal filtering, SUVr calculation, FC matrices computation, and Graph Theory analysis.
- `Multimodal_Brain_Imaging_Report.pdf`: Comprehensive technical report detailing the methodology, biochemical justifications, and results.
- `Project_Presentation.pdf`: Summary presentation of the analysis.
- `figures/`: Graphical outputs of the processing pipeline, including FC matrices, BOLD time series, and functional gradient scatterplots.
