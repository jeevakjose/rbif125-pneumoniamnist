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
Baseline training, the dropout experiment, and final test evaluation
are complete. The experiment was merged through pull request #1.
The Git revert demonstration is recorded on demonstrate-revert.

## Completed Google Colab notebook
https://colab.research.google.com/drive/1lwVh8ruz9IiBkyeXJEledfE7H8zry-6W?usp=sharing

## Limitations
This is an educational project, not a clinical diagnostic tool.
The dataset is imbalanced and uses low-resolution images.

## Dataset source
https://medmnist.com/

## Completed experiment and final evaluation
The full analysis is in PneumoniaMNIST_CNN_Dropout.ipynb.
It includes baseline training, the dropout experiment, model selection,
and final test evaluation.

| Model | Best validation loss | Validation accuracy |
|---|---:|---:|
| Baseline CNN (rerun) | 0.1016 | 95.99% |
| CNN with dropout (0.3) | 0.1046 | 95.99% |

The baseline was selected using its lower validation loss.
The original baseline notebook records an earlier run with loss 0.1019.

### Test results: selected baseline
- Test images: 624
- Accuracy: 84.94%
- Balanced accuracy: 80.26%
- ROC AUC: 0.9275
- True negatives: 144
- False positives: 90
- False negatives: 4
- True positives: 386

The model detected most pneumonia cases but mislabeled 90 normal
images as pneumonia. Test results were not used for further tuning.

### Git workflow
The experiment-dropout branch was merged through pull request #1.
On demonstrate-revert, commit daf78ee added a temporary README note.
Commit 87d51f5 reversed it using git revert, preserving both commits.
