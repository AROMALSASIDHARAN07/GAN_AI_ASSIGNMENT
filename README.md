# 🧠 GAN for MNIST Digit Generation (TensorFlow)

## 📌 Overview
This project implements a simple Generative Adversarial Network (GAN) using TensorFlow to generate synthetic handwritten digit images based on the MNIST dataset. The model learns the distribution of real digit images and produces new samples that resemble them.

---

## 🎯 Objective
The goal of this project is to:
- Understand the working principles of GANs.
- Train a generator to create realistic handwritten digits.
- Train a discriminator to distinguish between real and fake images.
- Observe adversarial training dynamics.

---

## 🏗️ Architecture

### Generator
**Layers:**
- Dense layer
- Batch Normalization
- LeakyReLU activation
- Conv2DTranspose layers (upsampling)
- Output layer with Tanh activation

**Output:** 28×28 grayscale image.

### Discriminator
**Layers:**
- Conv2D layers
- LeakyReLU activation
- Dropout
- Flatten layer
- Dense layer with Sigmoid activation

**Output:** Probability of image being real or fake.

---

## ⚙️ How GAN Works
- The generator creates fake images from random noise.
- The discriminator evaluates whether images are real or generated.
- Both networks compete and improve through adversarial training.
- Over time, generated images become more realistic.

---

## 📊 Training Observations
- Generator and discriminator losses fluctuate, which is expected in GAN training.
- Loss values stabilize, indicating balanced learning.
- Generated digit quality improves progressively.

---

## 🛠️ Requirements
Install dependencies before running:

```bash
pip install tensorflow numpy matplotlib
