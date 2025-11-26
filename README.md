# 🧠 AN2DL Challenges — Politecnico di Milano

This repository contains two deep learning projects developed for the course **Artificial Neural Networks and Deep Learning (AN2DL)** at Politecnico di Milano.  
Each project focuses on a different computer vision task and explores modern neural network architectures, preprocessing pipelines, and training strategies.

---

## 📁 Project 1 — Blood Cell Image Classification

A deep learning pipeline for classifying microscopic blood cell images into **8 classes**.

### Key points:
- Implemented and fine-tuned **CNNs** and **transfer learning** models (Xception, ConvNeXt, EfficientNet).
- Applied image preprocessing, dataset balancing, and advanced augmentation.
- Designed custom classification heads with TensorFlow/Keras.
- Achieved strong performance on the hidden test set (~0.89 public accuracy).

📂 Project folder: `Challenge1/`

---

## 🪐 Project 2 — Mars Terrain Semantic Segmentation

A semantic segmentation model for classifying Martian terrain from satellite imagery.

### Key points:
- Implemented **UNet** architectures with EfficientNet and ResNet encoders.
- Performed image preprocessing, patch extraction, and augmentations.
- Trained with IoU-based metrics and weighted losses to address class imbalance.
- Achieved stable and reliable segmentation performance.

📂 Project folder: `Challenge2/`

---

## 🛠️ Technologies
- Python, TensorFlow, Keras  
- CNNs, Transfer Learning, UNet  
- Image preprocessing & augmentation  
- Semantic segmentation metrics (IoU, Dice)
