Title:
Transfer Learning for Image Classification using Pre-trained CNN Models

Objective:
To apply transfer learning techniques using state-of-the-art CNN architectures (ResNet, VGG, Inception) pre-trained on ImageNet, and adapt them for classifying a custom dataset.

Problem Statement:
A labeled dataset with limited training samples is provided. Training a deep CNN from scratch may lead to overfitting. The task is to fine-tune a pre-trained model to leverage learned features and improve classification accuracy.

Implementation should include:

Data Preparation

Load and preprocess images (resize, normalize).

Split into training/validation/test sets.

Model Design (Transfer Learning)

Load pre-trained CNN (e.g., ResNet50, VGG16).

Freeze initial convolutional layers (feature extraction).

Replace final dense layers with new layers suitable for the dataset.

Training & Fine-tuning

Train with frozen base + new classifier head.

Fine-tune deeper layers for performance improvement.

Evaluation & Visualization

Evaluate accuracy on test set.

Use Grad-CAM to visualize model attention on sample predictions.

Expected Deliverables:

Python code for transfer learning.

Performance metrics (accuracy, precision, recall, F1-score). 

Dataset Options:

CIFAR-10 (10 classes)

Caltech-101 (object categories)

Custom dataset (small sample size).

