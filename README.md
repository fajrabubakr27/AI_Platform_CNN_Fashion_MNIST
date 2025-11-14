# Simple CNN for Fashion MNIST using Keras and PyTorch

This project provides a beginner-friendly implementation of a Convolutional Neural Network (CNN) to classify images from the Fashion MNIST dataset. The implementation is provided in a single Google Colab notebook, demonstrating how to build the same model using two popular deep learning frameworks: **Keras (with TensorFlow)** and **PyTorch**.

## About the Notebook

The notebook is designed to be simple, clean, and easy to follow for students and beginners in deep learning. It is divided into two main parts, with clear explanations for each code cell.

### Part 1: CNN with Keras

1.  **Load Data:** Imports necessary libraries and loads the Fashion MNIST dataset.
2.  **Preprocess Data:** Normalizes and reshapes the images for the CNN.
3.  **Build Model:** Defines a simple sequential CNN model (`Conv2D` -> `MaxPooling` -> `Flatten` -> `Dense`).
4.  **Compile and Train:** Compiles the model and trains it for 8 epochs.
5.  **Evaluate:** Evaluates the model on the test set and plots the training/validation accuracy and loss.

### Part 2: CNN with PyTorch

1.  **Load Data:** Imports PyTorch libraries and prepares the data using `DataLoader`.
2.  **Define Model:** Defines a simple CNN model by creating a class that inherits from `nn.Module`.
3.  **Define Loss and Optimizer:** Sets up the Cross-Entropy Loss and Adam optimizer.
4.  **Training Loop:** Implements a standard training loop for 8 epochs.
5.  **Evaluation Loop:** Evaluates the model's accuracy on the test set.
6.  **Sample Predictions:** (Optional) Shows a few sample images with their predicted and true labels.

## Dataset

The [Fashion MNIST dataset](https://github.com/zalandoresearch/fashion-mnist) is used for this project. It consists of 70,000 grayscale images (60,000 for training and 10,000 for testing) of 10 different clothing categories.


## Results

Both models achieve excellent performance with a simple architecture and a small number of training epochs:

*   **Keras Model Accuracy:** ~91.21%
*   **PyTorch Model Accuracy:** ~91.67 %

The training history plots also provide a good illustration of the learning process and the onset of overfitting, making it a great educational example.
