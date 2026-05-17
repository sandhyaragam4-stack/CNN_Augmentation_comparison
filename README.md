# CNN_Augmentation_comparison
This project compares the performance of Convolutional Neural Network (CNN) models trained with and without image augmentation for Tomato Mosaic Virus classification. The study evaluates how augmentation techniques affect model generalization and validation accuracy in agricultural image classification tasks.

# Project Objective
The main objective of this project is to classify tomato leaf images into:
- Healthy Tomato Leaves
- Tomato Mosaic Virus Infected Leaves
The project was carried out to understand how deep learning and computer vision techniques can be applied in agricultural disease detection.

# Dataset Used
Dataset: PlantVillage Dataset
Classes used:
- Tomato_healthy
- Tomato__Tomato_mosaic_virus

The dataset contains tomato leaf images collected for plant disease identification tasks.

# Tools and Libraries
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

# Deep Learning Techniques Used
- Convolutional Neural Networks (CNN)
- Image Preprocessing
- Image Augmentation
- Batch Normalization
- Dropout
- Early Stopping

# Data Preprocessing
The following preprocessing steps were performed:
- Image resizing
- Pixel value normalization
- Train-validation split
- Data augmentation for training images

Augmentation techniques used:
- Rotation
- Zooming
- Width shifting
- Height shifting
- Horizontal flipping

# CNN Model Architecture
The CNN model consists of:
- Convolution layers
- MaxPooling layers
- Batch Normalization
- Dropout layer
- Dense layers
- Sigmoid output layer
- 
# Model Comparison
Two CNN models were trained and compared:
| Model | Validation Accuracy |
| CNN without augmentation | 81.12% |
| CNN with augmentation | 90.05% |

# Observations
- The CNN model with image augmentation performed better than the model trained without augmentation.
- Augmentation helped improve model generalization by exposing the model to different variations of leaf images.
- The model trained without augmentation showed signs of overfitting.
- The project demonstrates the importance of preprocessing and augmentation in deep learning-based image classification.

# Output
The trained CNN models were saved after training and can be used for prediction on new tomato leaf images.
