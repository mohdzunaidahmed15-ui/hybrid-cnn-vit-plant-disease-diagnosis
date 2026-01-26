# hybrid-cnn-vit-plant-disease-diagnosis


This repository contains the implementation of a hybrid deep learning framework for plant disease diagnosis using leaf images. The proposed approach integrates a Convolutional Neural Network (CNN) and a Vision Transformer (ViT) to effectively capture both local texture features and global contextual dependencies for accurate multi-class disease classification.

The model has been evaluated on a large-scale plant disease dataset comprising 38 disease classes across multiple crop species and achieves a classification accuracy of **98.13%**.

---

## 📌 Overview

Plant diseases significantly impact agricultural productivity and food security. Traditional manual inspection methods are time-consuming, subjective, and often infeasible at scale. This project proposes a hybrid CNN–ViT architecture that combines:
- **EfficientNet-B7** for robust local feature extraction
- **Vision Transformer (ViT-B16)** for modeling long-range spatial relationships

The hybrid design leverages the complementary strengths of CNNs and Transformers to improve classification performance under varying lighting conditions, background complexity, and disease severity.

---

## 🧠 Model Architecture

- **CNN Backbone:** EfficientNet-B7 (pretrained on ImageNet)
- **Feature Projection:** 1×1 convolution to map CNN feature maps to ViT embedding space
- **Tokenization:** Flattened spatial tokens with learnable CLS token
- **Transformer Encoder:** ViT-B16 self-attention blocks
- **Classifier:** Fully connected layer for multi-class prediction (38 classes)

---



## ⚙️ Training Configuration

- **Input Size:** 224 × 224
- **Optimizer:** Stochastic Gradient Descent (SGD)
- **Learning Rate:** 0.003
- **Epochs:** 30
- **Loss Function:** Cross-Entropy Loss
- **Frameworks:** PyTorch, timm, HuggingFace Transformers

---

## 📊 Results

- **Overall Accuracy:** 98.13%
- **Macro Avg Precision / Recall / F1-score:** ~0.98
- Strong performance across multiple crops including tomato, grape, apple, corn, potato, and others.
- Robust classification under varying image conditions.

Detailed results and confusion matrices are discussed in the accompanying research paper.

---

## 🧪 Inference

The repository supports image-based inference directly in Google Colab. Users can upload a leaf image and obtain:
- Predicted disease class
- Confidence score

Refer to the provided notebook/scripts for inference execution.

---

## 📁 Repository Structure

