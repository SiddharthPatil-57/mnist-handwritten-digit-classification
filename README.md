# Handwritten Digit Classification using CNN and PyTorch

A deep learning project focused on handwritten digit recognition using the MNIST dataset and PyTorch.

The project implements and compares three neural network architectures, starting with a basic Artificial Neural Network (ANN), improving it with non-linearity, and finally developing a Convolutional Neural Network (CNN).

The final CNN achieves **98.31% test accuracy** on the MNIST test dataset.

## Project Overview

The objective of this project is to understand how different neural network architectures perform on image classification tasks and how CNNs improve image recognition.

The project covers:

- MNIST dataset exploration and visualization.
- Data loading using PyTorch DataLoader.
- Building neural networks from scratch using `torch.nn`.
- Implementing baseline ANN models.
- Developing a CNN architecture.
- Training and evaluating models.
- Comparing model performance.
- Generating predictions and a confusion matrix.
- Saving and loading trained model weights.

## Dataset

This project uses the [MNIST Handwritten Digit Dataset](https://www.kaggle.com/datasets/hojjatk/mnist-dataset).

| Property | Details |
|---|---|
| Training images | 60,000 |
| Testing images | 10,000 |
| Image dimensions | 28 × 28 |
| Color channels | 1 (Grayscale) |
| Number of classes | 10 |
| Classes | Digits 0–9 |

The dataset is loaded using `torchvision.datasets.MNIST`.

## Model Architectures

Three different neural network models were implemented and evaluated.

### Model 0 – Baseline ANN

Class: `MNISTModelV0`

Architecture:
- Flatten layer
- Linear layer (784 → 10)
- Output linear layer (10 → 10)

This model establishes a baseline using fully connected layers without an activation function between the linear layers.

### Model 1 – ANN with Non-linearity

Class: `MNISTModelV01`

Architecture:
- Flatten layer
- Linear layer
- ReLU activation
- Linear output layer
- ReLU activation

This model introduces non-linearity using ReLU activation functions.

### Model 2 – Convolutional Neural Network

Class: `MNISTModelV02`

The final model uses convolutional operations to learn spatial features from handwritten digit images.

Main components:
- Convolutional layers
- ReLU activation
- Max pooling
- Flattening
- Classification layers

This architecture achieved the best performance among the three models.

## Model Performance Comparison

| Model | Architecture | Test Accuracy |
|---|---|---:|
| MNISTModelV0 | Baseline ANN | 91.95% |
| MNISTModelV01 | ANN with ReLU | 93.18% |
| MNISTModelV02 | CNN | **98.31%** |

The CNN outperformed both baseline models, demonstrating the effectiveness of convolutional layers for image classification.

## Evaluation

The final CNN was evaluated using the complete MNIST test dataset.

**Test Accuracy: 98.31%**

Evaluation techniques used:
- Test loss
- Classification accuracy
- Confusion matrix
- Prediction visualization

The confusion matrix helps identify correctly classified digits and the classes that are occasionally misclassified.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pandas
- Scikit-learn
- TorchMetrics
- Mlxtend
- Jupyter Notebook

## Repository Structure

```text
mnist-handwritten-digit-classification/
│
├── README.md
├── notebooks/
│   └── Handwritten_Digit_Classification.ipynb
│
├── models/
│   └── Handwritten_Digit_Classification_using_CNN_with_PyTorch.pth
│
├── images/
│   ├── confusion_matrix.png
│   └── predictions.png
│
├── requirements.txt
└── .gitignore
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/SiddharthPatil-57/mnist-handwritten-digit-classification.git
```

### 2. Navigate to the project

```bash
cd mnist-handwritten-digit-classification
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

Windows:
```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks` directory.

The MNIST dataset will be downloaded automatically when the notebook is executed.

## Trained Model

The trained CNN weights are saved as a PyTorch state dictionary (`.pth`).

The checkpoint can be loaded using the corresponding `MNISTModelV02` architecture and `load_state_dict()`.

## Key Learnings

Through this project, I explored:

- Building neural networks using PyTorch.
- Understanding forward propagation and backpropagation.
- Working with activation functions.
- Understanding convolution and pooling operations.
- Implementing CNN architectures.
- Training models using optimizers and loss functions.
- Evaluating models using accuracy and confusion matrices.
- Comparing different neural network architectures.

## Author

**Siddharth Patil**

B.Tech – Artificial Intelligence and Data Science

[GitHub Profile](https://github.com/SiddharthPatil-57)
