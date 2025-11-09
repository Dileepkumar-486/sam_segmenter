# Hybrid Tumor Segmentation using SegNet and SAM

## 🧠 Overview
This repository contains an implementation of a **Hybrid Tumor Segmentation System** that integrates **SegNet** and **Segment Anything Model (SAM)** for accurate brain tumor segmentation.  
The model leverages deep learning for medical image analysis using MRI scans, combining encoder-decoder architectures with prompt-based segmentation for enhanced precision.

---

## 🚀 Features
- Combines **SegNet** and **SAM (Segment Anything Model)** for hybrid segmentation.
- Supports **BraTS 2021 Dataset** for training and evaluation.
- Efficient MRI preprocessing with **NIfTI (.nii)** handling.
- Integrates **PyTorch**, **OpenCV**, **NumPy**, and **Matplotlib** for visualization.
- Designed for **Colab** or **local GPU environments**.

---

## 📂 Dataset
- **Dataset**: [BraTS 2021](https://www.med.upenn.edu/cbica/brats2021/)
- The dataset includes MRI modalities: **T1, T1CE, T2, FLAIR**.
- Ground truth masks are provided for tumor sub-regions.
- Make sure to organize the dataset as:
/data/
- BraTS2021_00000/
   - BraTS2021_00000_flair.nii.gz
   - BraTS2021_00000_t1.nii.gz
   - BraTS2021_00000_t1ce.nii.gz
   - BraTS2021_00000_t2.nii.gz
   - BraTS2021_00000_seg.nii.gz


---

## 🧩 Architecture
1. **SegNet Backbone** – Encoder-decoder architecture for pixel-level feature extraction.  
2. **SAM Integration** – Refines segmentation masks using prompt-based fine-tuning.  
3. **Post-Processing** – Morphological operations and ensemble mask fusion for better accuracy.  

---

## ⚙️ Requirements
Install the dependencies using pip:


pip install torch torchvision nibabel scikit-image opencv-python matplotlib tqdm albumentations simpleitk scipy scikit-learn pandas

## 💻 Usage
Run the notebook in Google Colab or locally:
jupyter notebook hybrid-tumor-segmentation.ipynb

## 📈 Results
- Achieves high precision segmentation of tumor regions.
- Improved generalization with the hybrid SegNet + SAM approach.
- Visual outputs include MRI slices with predicted tumor masks for interpretability.

## 🔮 Future Improvements

- Implement real-time inference pipeline.
- Extend to 3D segmentation.
- Integrate attention-based feature enhancement.
- Explore SAM fine-tuning for medical datasets.
