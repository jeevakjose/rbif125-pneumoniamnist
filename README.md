# PneumoniaMNIST Chest X-Ray Classification

RBIF 125 Assignment 5: binary classification of normal and pneumonia
chest X-rays using a convolutional neural network in Google Colab.

## Dataset
PneumoniaMNIST from MedMNIST:
- Training: 4,708 images
- Validation: 524 images
- Test: 624 images
- Input: 28 × 28 grayscale images
- Labels: 0 = normal; 1 = pneumonia

The provided splits are kept separate. Model selection uses validation
loss; the test set is reserved for final evaluation.

## Baseline model
Two convolutional layers with ReLU and max pooling, followed by a
fully connected classifier.

- Optimizer: Adam
- Learning rate: 0.001
- Batch size: 128
- Training: 10 epochs
- Seed: 42
- Selected epoch: 8
- Best validation loss: 0.1019
- Validation accuracy at selected epoch: approximately 95.8%

## Running the notebook
Open PneumoniaMNIST_CNN.ipynb in Google Colab, select a GPU runtime,
and run the cells in order. The notebook installs MedMNIST and
downloads the dataset automatically.

## Project status
Baseline training is complete. A model experiment, final test
evaluation, and Git branch/pull request/revert demonstrations
will be added.

## Limitations
This is an educational project, not a clinical diagnostic tool.
The dataset is imbalanced and uses low-resolution images.

## Dataset source
https://medmnist.com/

Temporary note for the Git revert demonstration.
