# Face De-identification & Adversarial Attacks

This project explores privacy protection techniques for facial recognition systems. We implement and evaluate two main approaches: **Differential Identification (DP)** and **Adversarial Attacks (FGSM)**, to de-identify facial images while analyzing the trade-off between model accuracy and visual privacy.

## 📌 Project Overview

Facial recognition technology poses significant privacy concerns. This research aims to add an extra layer of protection to facial images, making it difficult for recognition models to identify the subject while retaining some visual information.

We conducted experiments using:
1.  **Differential Privacy (DP):** Adding Laplace noise with Pixelization and Blurring.
2.  **Adversarial Attacks:** Using the Fast Gradient Sign Method (FGSM) to generate adversarial examples.

## 🛠 Techniques & Methods

### 1. Differential Privacy (DP)
We applied DP noise to facial images to reduce the probability of identification.
* **Mechanisms:**
    * **DP-Pixelization:** Pixel sizes of 10 and 20.
    * **DP-Blur:** Blur kernels of 5 and 15.
* **Parameters:** Tested with Epsilon ($\epsilon$) values of 0.1, 0.5, and 1.0.
* **Observation:** Lower epsilon values (stronger privacy) significantly reduced model accuracy but also degraded visual quality.

### 2. Adversarial Attacks
We implemented **FGSM (Fast Gradient Sign Method)** to attack the recognition model.
* **Method:** $adv\_x = x + \epsilon \cdot \text{sign}(\nabla_x J(\theta, x, y))$
* **Goal:** To maximize the loss function and mislead the model without heavily destroying the visual features of the face.
* **Result:** FGSM successfully dropped the model accuracy with less visual distortion compared to aggressive Differential Privacy methods.

## 📊 Dataset

* **Source:** AT&T Database of Faces (formerly "The ORL Database of Faces").
* **Structure:** 40 distinct subjects, 10 different images per subject.
* **Split:** 9 images for training, 1 image for testing (9:1 ratio).

## 📈 Experimental Results

### Differential Privacy
* Implementing DP noise (Laplace) causes a significant drop in recognition accuracy.
* **Key Finding:** The order of processing (DP then Blur) affects the privacy guarantee. Blurring might mask the DP noise, potentially affecting the expected privacy budget.

### Adversarial Attacks (FGSM)
* **Epsilon Sensitivity:** Even small perturbations (epsilon $\approx$ 0.05 - 0.1) caused a sharp decline in accuracy.
* **Visual Impact:** Adversarial examples retained better visual recognizability for humans compared to heavy pixelization or blurring, while successfully fooling the machine learning model.

## 💻 Requirements

* Python 3.x
* PyTorch
* NumPy
* Matplotlib (for visualization)

---
*This project was conducted as a final term paper for the Introduction to Information Security course.*