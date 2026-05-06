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
* Additional experiments were conducted using the same dataset converted to **grayscale images** in order to evaluate the contribution of color information to the model’s performance.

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

To identify the optimal model configuration, hyperparameter tuning was applied starting from the third baseline architecture. For this purpose, **Hyperband** from the `keras_tuner` library was used.

Hyperband iteratively trains multiple models with different hyperparameter configurations for a limited number of epochs and gradually allocates more resources to the best-performing candidates. This makes it possible to efficiently explore the search space while keeping computational costs under control.

The best-performing architecture obtained is:

* Conv layers: **64, 64, 128 filters**
* Dense layers: **64, 64, 16 neurons**
* Validation accuracy: **~76%**

---

### Final Model

Using the optimal configuration identified through Hyperband, the final model was trained for **70 epochs**, achieving:

* Final accuracy: **82.55%**
* Maximum accuracy: **82.91%**

During training, the **ReduceLROnPlateau** callback from Keras was used to dynamically adjust the learning rate.

This callback monitors a selected performance metric (such as validation loss or accuracy) and reduces the learning rate when improvements stagnate. This helps the model converge more effectively by enabling finer updates in later training stages, improving both performance and stability.

---

### Final Model with Regularization (Dropout)

To address overfitting, **dropout layers** were added in the dense part of the network.

The model was trained for **70 epochs**, resulting in:

* Final accuracy: **77.64%**
* Maximum accuracy: **77.64%**

Although dropout is meant to improve generalization by randomly deactivating neurons during training, in this case it slightly reduced performance compared to the non-regularized model. This suggests that further tuning of the dropout rate may be needed.

---

### Final Model – Grayscale Experiments

The same architecture was also evaluated using a dataset converted to **grayscale images**. The only change in the model was the input shape, adjusted to **(224, 224, 1)** to account for the single-channel format.

The model was trained for **70 epochs**, achieving:

* Final accuracy: **71.09%**
* Maximum accuracy: **71.09%**

These results highlight the importance of **color information** in flower classification tasks, as performance dropped significantly when color features were removed.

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
