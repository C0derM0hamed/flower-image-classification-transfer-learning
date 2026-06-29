#  Flower Image Classification using Transfer Learning

## Project Overview

This project implements an image classification pipeline using **Transfer Learning** with **MobileNetV2** pre-trained on the **ImageNet** dataset.

The model classifies flower images into five categories:

* Daisy
* Dandelion
* Rose
* Sunflower
* Tulip

The project covers the complete deep learning workflow including data preprocessing, data augmentation, model training, evaluation, and visualization.

---

## Dataset

**Flowers Recognition Dataset**

Number of classes: **5**

Classes:

* Daisy
* Dandelion
* Rose
* Sunflower
* Tulip

---

## Model

* Transfer Learning
* MobileNetV2 (ImageNet Weights)
* Frozen Feature Extractor
* Custom Classification Head
* Adam Optimizer
* Sparse Categorical Crossentropy Loss

---

## Data Preprocessing

The following preprocessing steps were applied:

* Resize images to **224 × 224**
* Image normalization using MobileNetV2 preprocessing
* Data augmentation:

  * Random Horizontal Flip
  * Random Rotation
  * Random Zoom

Dataset split:

* Training Set
* Validation Set
* Test Set

---

## Installation

Clone the repository

```bash
git clone <repository-url>
```

Install the required libraries

```bash
pip install -r requirements.txt
```

Open and run

```text
notebooks/FlowerRecognition.ipynb
```

---

## Results

The model was evaluated using the Test dataset after training.

Evaluation includes:

* Test Accuracy
* Confusion Matrix
* Classification Report

---
## Training Loss

![Training Loss](images/training_loss.png)

## Training Accuracy

![Training Accuracy](images/training_accuracy.png)

---

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

---

## Repository Structure

```text
FLOWERS_REC/

│── data/
│
│── images/
│   ├── training_accuracy.png
│   └── confusion_matrix.png
│
│── models/
│   ├── flower_classifier.keras
│   └── label_mapping.json
│
│── notebooks/
│   └──transfer_learning_evaluation.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Technologies Used

* Python
* TensorFlow / Keras
* MobileNetV2
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Pillow
* KaggleHub
