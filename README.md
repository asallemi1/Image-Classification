# Image-Classification
Deep learning project for image classification of flowers using Convolutional Neural Networks (CNNs), with experiments on architectures, grayscale images, hyperparameter tuning (Hyperband), and regularization techniques such as dropout.

---

# Flowers Classification with CNNs

## Overview

This project focuses on the design, training, and evaluation of deep learning models for image classification.
The goal is to accurately classify images of flowers into five categories:

* 🌼 Daisy
* 🌿 Dandelion
* 🌹 Rose
* 🌻 Sunflower
* 🌷 Tulip

The project explores different Convolutional Neural Network (CNN) architectures, hyperparameter optimization techniques, and regularization strategies to improve model performance and generalization.

---

## Objectives

* Build and train CNN models for multi-class image classification
* Compare different network architectures
* Evaluate the impact of:

  * Image preprocessing (RGB vs grayscale)
  * Hyperparameter tuning
  * Regularization techniques (dropout)
* Analyze model performance using standard evaluation metrics

---

## Dataset

The dataset consists of **3,670 images** distributed across five classes:

| Class     | Images |
| --------- | ------ |
| Daisy     | 633    |
| Dandelion | 898    |
| Rose      | 641    |
| Sunflower | 699    |
| Tulip     | 799    |

### Data Processing

* Images resized to **224×224 pixels**
* Dataset split into:

  * **Training:** 70%
  * **Validation:** 15%
  * **Test:** 15%
* Additional experiments performed using **grayscale images**

---

## Methodology

### CNN Architectures

Three baseline architectures were evaluated:

* **Architecture 1**

  * 2 Conv2D layers (16, 32 filters)
  * 1 Dense layer (16 neurons)

* **Architecture 2**

  * 2 Conv2D layers (kernel size 5)
  * 1 Dense layer (16 neurons)

* **Architecture 3**

  * 3 Conv2D layers (16, 16, 32 filters)
  * 3 Dense layers (32, 16, 8 neurons)

All models used:

* **Adam optimizer**
* Learning rate: `0.001`

---

### Hyperparameter Optimization

Hyperparameter tuning was performed using **Hyperband** (via Keras Tuner), resulting in the best-performing architecture:

* Conv layers: **64, 64, 128 filters**
* Dense layers: **64, 64, 16 neurons**
* Validation accuracy: **~76%**

---

### Regularization (Dropout)

Dropout layers were introduced in the dense section to reduce overfitting.

* Final accuracy with dropout: **77.64%**
* Improved generalization compared to baseline models

---

### Grayscale Experiments

The same architecture was tested on grayscale images:

* Final accuracy: **71.09%**

This highlights the importance of **color information** in flower classification tasks.

---

## Results

### Model Comparison

| Model Type      | Accuracy     |
| --------------- | ------------ |
| Baseline CNN    | up to 82.91% |
| Grayscale Model | 71.09%       |
| CNN + Dropout   | 77.64%       |

### Key Insights

* Color information significantly improves classification performance
* Dropout helps reduce overfitting but must be carefully tuned
* Some flower classes are harder to distinguish due to visual similarity

---

## Evaluation Metrics

* **Accuracy & Loss Curves**

  * Used to monitor training and validation performance
  * Help identify overfitting/underfitting

* **Confusion Matrix**

  * Provides class-wise performance analysis
  * Highlights misclassification patterns between similar classes

---

## Future Work

* Fine-tune dropout and other hyperparameters
* Apply data augmentation techniques
* Address class imbalance
* Experiment with transfer learning (e.g., ResNet, VGG)
* Perform cross-validation for more robust evaluation

---

## License

This project is intended for academic purposes.
