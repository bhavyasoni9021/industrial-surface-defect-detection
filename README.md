# Industrial Surface Defect Detection using Deep Learning

This project presents a deep learning framework for automated detection and classification of industrial surface defects using the **NEU Steel Surface Defect Dataset**. The system evaluates multiple modern deep learning architectures including CNNs, residual networks, and transformer-based models under a unified training and evaluation pipeline.

The goal is to improve accuracy and robustness of defect detection systems used in manufacturing quality inspection.

---

## Problem Statement

Industrial manufacturing processes such as steel rolling and casting frequently produce surface defects due to mechanical stress, temperature variation, contamination, or handling errors. These defects can significantly reduce the structural integrity and reliability of industrial components.

Traditional inspection methods rely on manual visual inspection which is:

* Time consuming
* Prone to human error
* Inconsistent under varying conditions

This project proposes an **AI-based automated inspection system** using deep learning models to detect and classify surface defects.

---

## Dataset

The project uses the **NEU Steel Surface Defect Dataset**, a widely used benchmark dataset for industrial defect classification.

### Defect Classes

The dataset contains six defect categories:

1. Crazing
2. Inclusion
3. Patches
4. Pitted Surface
5. Rolled-in Scale
6. Scratches

### Dataset Size

* Total Images: 1800
* Images per Class: 300
* Image Type: Grayscale steel surface images

### Dataset Split

* Training Set: 1440 images
* Validation Set: 360 images

Images are resized to **128 × 128** and normalized before training.

---

## Data Preprocessing

The preprocessing pipeline includes:

* Image resizing to 128×128
* Conversion of grayscale images to RGB format
* Pixel normalization
* Dataset splitting (80/20)
* Data augmentation

### Data Augmentation Techniques

To improve model generalization:

* Horizontal flipping
* Random rotation
* Zoom scaling
* Brightness and contrast adjustments

Data augmentation helps prevent overfitting due to the limited dataset size.

---

## Deep Learning Models Implemented

The project evaluates **multiple deep learning architectures** under identical experimental conditions.

### CNN Based Models

* Baseline CNN
* Custom CNN
* LeNet
* AlexNet
* VGG16

### Residual and Advanced CNN Models

* ResNet50
* ResNet50 (Fine-Tuned)
* ResNet101
* ResNeXt50
* WideResNet
* SENet

### Modern CNN Architectures

* EfficientNetB3
* MobileNetV2
* ConvNeXtTiny
* ConvNeXtBase

### Transformer Based Models

* Vision Transformer (ViT)
* CNN–Transformer Hybrid

All models were trained using **transfer learning with ImageNet pretrained weights**.

---

## Training Strategy

A **two-phase transfer learning strategy** was used:

### Phase 1 – Frozen Backbone Training

* Backbone layers frozen
* Only classification layers trained

### Phase 2 – Fine Tuning

* Selected backbone layers unfrozen
* Reduced learning rate
* Domain adaptation to defect features

Example improvement:

ResNet50
Initial Accuracy: ~65%
After Fine-Tuning: ~92.83%

---

## Training Configuration

Training environment:

* Framework: TensorFlow / Keras
* Programming Language: Python
* Hardware: NVIDIA Tesla T4 GPU (Google Colab)

### Hyperparameters

* Optimizer: Adam
* Batch Size: 32
* Learning Rate Phase 1: 1e-4
* Learning Rate Phase 2: 1e-5
* Epochs Phase 1: 15
* Epochs Phase 2: 15
* Dropout: 0.4 – 0.5

Early stopping and learning rate scheduling were used to stabilize training.

---

## Evaluation Metrics

Model performance is evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

## Results

The comparative analysis shows that transformer-based architectures outperform traditional CNN models.

### Top Performing Models

| Model                  | Validation Accuracy |
| ---------------------- | ------------------- |
| Vision Transformer     | **97.43%**          |
| CNN-Transformer Hybrid | 96.49%              |
| SENet                  | 96.35%              |
| AlexNet                | 94.59%              |
| VGG16                  | 94.19%              |

The **Vision Transformer achieved the highest validation accuracy of 97.43%**.

---

## Project Pipeline

The overall deep learning pipeline consists of:

Dataset → Preprocessing → Data Augmentation → Model Training → Evaluation → Best Model Selection

---

## Project Structure

```
industrial-surface-defect-detection
│
├── figures
│   ├── augmentation_effect.png
│   ├── dataset_distribution.png
│   ├── model_accuracy_comparison.png
│   ├── system_pipeline.png
│   └── top_models.png
│
├── notebooks
│   ├── 01_data_preprocessing_and_baseline_models.ipynb
│   ├── 02_transfer_learning_and_advanced_models.ipynb
│   └── 03_final_model_comparison_and_analysis.ipynb
│
├── paper
│   └── industrial_surface_defect_detection_research_paper.pdf
│
├── presentation
│   └── industrial_surface_defect_detection_presentation.pdf
│
├── results
│   └── model_comparison_results.csv
│
├── README.md
└── requirements.txt
```

---

## Industrial Impact

The proposed system enables automated defect inspection in manufacturing environments and supports Industry 4.0 automation systems.

Benefits include:

* Reduced manual inspection
* Improved defect detection accuracy
* Faster quality control
* Lower manufacturing losses

---

## Future Work

Possible extensions include:

* Real-time video-based inspection
* Edge AI deployment
* Lightweight transformer models
* Multi-modal industrial defect detection
* Explainable AI for defect localization

---

## Authors

Bhavya Soni
SRM Institute of Science and Technology
Chennai, India

Arnisha Dhar
SRM Institute of Science and Technology
Chennai, India
