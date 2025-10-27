CIFAR-10 Image Classification using CNN

This project implements a Convolutional Neural Network (CNN) from scratch using PyTorch to classify images from the CIFAR-10 dataset. The model is trained to recognize 10 object categories, including airplanes, cars, birds, and ships.

Overview

The goal of this project is to understand how CNNs can automatically extract features from images and perform classification. The project includes data preprocessing, model design, training, evaluation, and visualization.

Features

Implemented a custom CNN architecture using PyTorch

Used batch normalization, ReLU activation, and dropout for better generalization

Trained and evaluated on the CIFAR-10 dataset

Visualized training loss and accuracy

Achieved consistent test performance across multiple runs

Dataset

CIFAR-10 dataset contains 60,000 color images (32x32 pixels) divided into 10 classes:
airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

Technologies Used

Python

PyTorch

Torchvision

NumPy

Matplotlib

Project Structure
├── data/                 # Dataset directory (auto-downloaded)
├── cnn_01.ipynb          # Main Jupyter Notebook
├── models/               # CNN model definition (if modularized)
├── outputs/              # Saved model and training logs
└── README.md             # Project documentation

Results

The model achieved around 85.6% accuracy on the test dataset after 100 epochs.

