# MNIST Classification using CNN and RNN

This project implements Deep Learning models using PyTorch for handwritten digit classification on the MNIST dataset.

The project includes:

- Convolutional Neural Network (CNN)
- Recurrent Neural Network (RNN)

Both models were trained and evaluated on the MNIST handwritten digit dataset.

---

# Project Overview

The goal of this project is to understand how Deep Learning models process image data internally and perform classification.

This project helped in understanding:

- Tensor shapes
- CNN feature extraction
- MaxPooling
- Fully Connected Layers
- RNN sequence processing
- Hidden states
- Forward propagation
- Training and validation flow
- Overfitting analysis

---

# Dataset

Dataset Used:
- MNIST Handwritten Digits Dataset

Image Size:
- 28 × 28 grayscale images

Classes:
- Digits from 0 to 9

---

# Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib

---

# CNN Architecture

CNN Model Includes:

- Conv2D Layers
- ReLU Activation
- MaxPooling
- Fully Connected Layers

The CNN model learns:
- edges
- curves
- spatial features
- digit structures

---

# RNN Architecture

RNN treats each image row as a sequence timestep.

Input Shape:
- Batch × Sequence Length × Input Size

The RNN model helped in understanding:
- hidden states
- sequence processing
- timestep flow
- sequential learning

---

# Training Results

## CNN Accuracy
- Achieved around 99% accuracy on MNIST

## RNN Accuracy
- Achieved strong classification performance on MNIST

---

# Key Learnings

- Difference between CNN and RNN
- Feature extraction in CNN
- Sequence processing in RNN
- Tensor reshaping and flattening
- Forward propagation
- Validation loss analysis
- Overfitting understanding
- Deep Learning workflow in PyTorch

---

# Project Structure

```bash
├── cnn_model.py
├── rnn_model.py
├── train.py
├── requirements.txt
├── README.md
