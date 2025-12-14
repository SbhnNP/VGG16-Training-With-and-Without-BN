# VGG16 Batch Normalization Comparison on CIFAR-10

This repository contains a controlled comparison of **VGG16 trained on the CIFAR-10 dataset with and without Batch Normalization**. The purpose of this project is to demonstrate how Batch Normalization affects **early training dynamics** in deep convolutional neural networks.

Two Jupyter notebooks are provided. Both notebooks share the same training configuration and differ only in the inclusion of Batch Normalization layers.

---

## Repository Contents

- **VGG16_With_BN.ipynb**  
  VGG16 trained with Batch Normalization layers applied after each convolution.

- **VGG16_Without_BN.ipynb**  
  VGG16 trained without Batch Normalization, using only convolution and ReLU layers.

---

## Experimental Setup

- Dataset: CIFAR-10 (32×32 RGB images, 10 classes)
- Architecture: VGG16
- Training epochs: 2
- Optimizer, learning rate, batch size, preprocessing: identical across notebooks
- Evaluation metric: validation accuracy

Batch Normalization is the only variable between the two experiments.

---

## Key Observation

After two epochs, VGG16 with Batch Normalization achieves **significantly higher validation accuracy**, while the model trained without Batch Normalization remains near random-guess performance. This highlights the importance of Batch Normalization for stable and efficient training of deep CNNs.

---

## Notes

- The notebooks are intentionally trained for a small number of epochs to emphasize **training behavior**, not final accuracy.
- A VGG16 model without Batch Normalization can eventually learn, but typically requires more epochs and careful hyperparameter tuning.
