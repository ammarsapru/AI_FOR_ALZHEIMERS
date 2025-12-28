# 🧠 AI for Alzheimer's: Multi-Modal Diagnostic System

## 🌟 Project Overview
This project presents a sophisticated, multi-modal AI system designed to assist clinicians in the early detection and classification of Alzheimer's Disease. By integrating **Genetic Markers** and **MRI Spatial Radiomics**, the system provides a high-confidence diagnostic tool backed by **Explainable AI (SHAP)**.

---

## 🎯 The Problem It Solves
Alzheimer's diagnosis is often complex, relying on subjective cognitive tests or expensive, single-modality imaging. 
- **Modality Gap**: Most systems use either genetics or imaging, but rarely both in a unified clinical workflow.
- **The "Black Box" Problem**: Deep learning models often lack transparency, making it difficult for doctors to trust their predictions.
- **Early Detection**: Identifying "Very Mild" vs. "Mild" dementia is critical for early intervention but challenging for human observation alone.

This system solves these problems by providing a **weighted fusion** of data types and **local explanations** for every patient prediction.

---

## 🚀 What We Accomplished
- **High-Precision Classification**:
    - **Genetics**: Achieved **100% accuracy** on genotype group classification using XGBoost.
    - **MRI (Internal)**: Achieved **93% accuracy** on the training validation set.
    - **MRI (External Validation)**: Achieved **97.53% accuracy** on an independent dataset of 6,400 scans, demonstrating exceptional generalization.
- **Clinical Dashboard**: Developed an interactive Gradio interface for real-time patient analysis.
- **Robust Validation**: Successfully aligned model logic with real-world data distributions across four diagnostic classes: *Non-Demented, Very Mild, Mild, and Moderate Dementia*.

---

## 🛠️ How We Did It

### 1. Data Engineering
- **Genetics**: Processed 130 genetic markers, handling class imbalances with synthetic sample weighting.
- **MRI Spatial Radiomics**: Instead of simple statistics, we extracted **1,024 spatial features** per scan by resizing images to 32x32 and normalizing pixel intensities. This allows the XGBoost model to "see" structural patterns in the brain.

### 2. Machine Learning Architecture
- **Model**: Dual **XGBoost** classifiers optimized for multi-class probability output.
- **Fusion Logic**: A weighted decision engine that prioritizes high-reliability genetic markers (90% weight) while incorporating structural MRI evidence (10% weight).
- **Class Balancing**: Implemented `compute_sample_weight` to ensure the model performs accurately even on rare classes like "Moderate Demented."

### 3. Explainable AI (XAI)
- Integrated **SHAP (SHapley Additive exPlanations)** to provide:
    - **Global Importance**: Which genes or brain regions matter most across the population.
    - **Local Explanations**: For a specific patient, exactly which features drove the "Demented" vs. "Non-Demented" prediction.

---

## 📊 Technical Stack
- **Language**: Python (Jupyter Notebook)
- **ML Framework**: XGBoost, Scikit-Learn
- **Imaging**: PIL, NumPy
- **Interpretability**: SHAP
- **UI/UX**: Gradio
- **Data Handling**: Pandas, PyArrow (Parquet)

---

## 📂 Workspace Structure
- `submission.ipynb`: The core diagnostic pipeline (7 Steps).
- `data/`: Contains the primary training Parquet and Genetic `.npz` files.
- `archive/`: External validation dataset (6,400 images).
- `README.md`: Project documentation.

---

## 🩺 Clinical Disclaimer
*This system is a research prototype intended for clinical decision support and should not be used as a standalone diagnostic tool without professional medical oversight.*
