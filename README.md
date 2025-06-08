# Devanagari Handwritten Character Recognition

This repository contains a neural network model for recognizing handwritten Devanagari characters and digits using the DHCD dataset.

## Overview

Devanagari is a widely used script in South Asia, employed for several languages including Hindi, Marathi, and Nepali. This project aims to classify handwritten characters and digits in the Devanagari script using a simple deep learning model.

## Dataset

The [Devanagari Handwritten Character Dataset (DHCD)](https://github.com/Prasanna1991/DHCD_Dataset) contains 46 unique classes:
- **Characters**: 36 classes representing Devanagari script characters.
- **Digits**: 10 classes representing Devanagari numerals.

## Features

- **Preprocessing**: Normalization and shuffling of training data.
- **Model Architecture**:
  - Flatten input of size (32x32).
  - Dense layers with activation functions: `leaky_relu`, and `softmax`.
  - Output layer for 46 classes.
- **Loss Function**: Sparse categorical cross-entropy.
- **Optimizer**: Adam.
- **Evaluation Metrics**: Accuracy.
