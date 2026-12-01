# MNIST Digit Recognition Using ANN

## Description
This project implements an Artificial Neural Network (ANN) using TensorFlow and Keras to recognise handwritten digits (0–9) from the MNIST dataset.

The model is trained on 60,000 handwritten digit images and evaluated using 10,000 test images to predict the correct digits.

## Technologies Used
- Python
- TensorFlow & Keras
- NumPy
- Matplotlib
- Google Colab

## Dataset
- **Dataset:** MNIST
- **Training Images:** 60,000
- **Testing Images:** 10,000
- **Image Size:** 28 × 28 pixels
- **Classes:** Digits 0–9

## Project Workflow
1. Import required libraries.
2. Load the MNIST dataset.
3. Display sample handwritten images.
4. Normalize pixel values between 0 and 1.
5. Build an Artificial Neural Network with:
   - Flatten input layer
   - Dense hidden layer with 128 neurons (ReLU)
   - Output layer with 10 neurons (Softmax)
6. Compile the model using the Adam optimizer.
7. Train the model for 5 epochs.
8. Visualize training and validation accuracy.
9. Evaluate the model using test data.
10. Predict handwritten digits and compare actual and predicted values.

## Objective
To understand the fundamentals of Artificial Neural Networks and implement a handwritten digit recognition system using deep learning.

## Platform
Developed and executed using Google Colab.
