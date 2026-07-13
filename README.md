# MNIST Autoencoder using PyTorch

## Overview

This project implements a Vanilla Autoencoder using PyTorch to reconstruct handwritten digits from the MNIST dataset.

The model learns a compressed latent representation of images through an Encoder and reconstructs them using a Decoder.

This project was built as part of my deep learning learning journey to understand representation learning, dimensionality reduction, and image reconstruction.

---

## Features

- MNIST Dataset
- Fully Connected Autoencoder
- Encoder-Decoder Architecture
- Image Reconstruction
- Training using MSE Loss
- Adam Optimizer
- Reconstruction Error Visualization
- Training Loss Visualization

---


## Architecture

Encoder

784 → 256 → 128 → 64 → 32

Decoder

32 → 64 → 128 → 256 → 784

---


## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib

---

## Future Improvements

- Denoising Autoencoder
- Convolutional Autoencoder
- Variational Autoencoder
- Document Image Reconstruction
- OCR Integration

---

## Author

Meenakshi Rakesh Pai
