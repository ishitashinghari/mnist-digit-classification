# mnist-digit-classification

Deep Neural Network for MNIST Digit Classification

Overview
This project implements a Deep Neural Network (DNN) using TensorFlow/Keras to classify handwritten digits from the MNIST dataset. The model learns to recognize digits (0–9) from 28×28 grayscale images.

Dataset
The project uses the MNIST dataset, which contains:
60,000 training images
10,000 testing images
10 classes (digits 0–9)
Image size: 28 × 28 pixels
Data Preprocessing

The following preprocessing steps were performed:
Normalized pixel values from [0,255] to [0,1]
Flattened each 28×28 image into a 784-dimensional vector
Converted labels to one-hot encoded vectors
Model Architecture
Input Layer (784 neurons)
        ↓
Dense Layer (128 neurons, ReLU)
        ↓
Dense Layer (64 neurons, ReLU)
        ↓
Dropout (0.3)
        ↓
Output Layer (10 neurons, Softmax)
Activation Functions
ReLU for hidden layers
Softmax for multi-class classification
Regularization

A Dropout layer with a rate of 0.3 was used to reduce overfitting.

Training Configuration
Optimizer: Adam
Loss Function: Categorical Crossentropy
Epochs: 10
Framework: TensorFlow / Keras
Results

The model was evaluated on the MNIST test set and achieved high classification accuracy on handwritten digit recognition.

Example prediction:

Predicted Label: 7
True Label: 7
Features Demonstrated
Deep Neural Networks (DNN)
Multi-class Classification
One-Hot Encoding
Dropout Regularization
TensorFlow/Keras Model Training
Model Evaluation and Prediction
Technologies Used
Python
TensorFlow
Keras
NumPy
Matplotlib
Scikit-Learn
