This project implements a Handwritten Digit Recognition system using a Convolutional Neural Network (CNN). The model is trained on the MNIST dataset to classify handwritten digits (0–9) with high accuracy and is integrated with a graphical user interface for real-time predictions.

Objective
  Recognize handwritten digits using deep learning
  Build an efficient CNN model
  Provide a user-friendly GUI for digit input and prediction

Methodology
Dataset: MNIST dataset (70,000 grayscale images)
Preprocessing
  Normalization of pixel values (0–1 range)
  Reshaping images to (28×28×1) for CNN input
Model Architecture
  3 Convolutional layers (64 filters + ReLU + MaxPooling)
  Flatten layer
  Dense layers (64 → 32 units)
  Output layer (10 classes with Softmax)
Training
  Optimizer: Adam
  Loss: Sparse Categorical Crossentropy
  Epochs: 5
  Validation split: 30%

Tech Stack
  Python
  TensorFlow / Keras
  NumPy
  OpenCV
  Tkinter
  PIL

Features
  CNN-based digit classification
  Interactive GUI using Tkinter
  Real-time digit drawing and prediction
  Image preprocessing pipeline

How it Works
  User draws digit on GUI canvas
  Image is captured and preprocessed
  Converted to grayscale and resized (28×28)
  Model predicts digit
  Output displayed on screen

Results
  Accuracy: 96.59%
  Validation Accuracy: 97.07%

Project Structure
code/
│── Model.ipynb
│── User Interface.ipynb
│── README.md
│── .gitignore

Note
Model file is not included to keep repository lightweight
Dataset is loaded using Keras

Future Scope
  Improve performance for diverse handwriting styles
  Deploy as web or mobile application
  Optimize model for real-time processing

Author: Joshna G
