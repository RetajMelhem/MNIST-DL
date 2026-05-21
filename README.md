# MNIST DL

## Project Overview

This project applies transfer learning to the Fashion-MNIST dataset using pretrained convolutional neural networks from `torchvision`.

The main work is in the notebook [`pretrained.ipynb`](./pretrained.ipynb), with exported report versions in [`pretrained.pdf`](./pretrained.pdf) and [`pretrained.docx`](./pretrained.docx).

## Features

- Loads the Fashion-MNIST dataset with automatic download.
- Preprocesses grayscale images into 3-channel `224x224` inputs.
- Trains and evaluates three pretrained models:
  - ResNet18
  - MobileNetV2
  - EfficientNet-B0
- Displays a sample image from the dataset before training.
- Prints epoch loss values and final test accuracy for each model.

## Project Structure

```text
MNIST DL/
|-- pretrained.ipynb
|-- pretrained.pdf
`-- pretrained.docx
```

Note: when the notebook is executed, the dataset is downloaded to a local `data/` folder.

## Dataset / Inputs

- Dataset: `FashionMNIST` from `torchvision.datasets`
- Training data path in code: `./data`
- Input preprocessing:
  - convert grayscale images to 3 channels
  - resize to `224x224`
  - convert to tensor
  - normalize with mean/std `(0.5, 0.5, 0.5)`

The notebook also defines these class labels:

- T-shirt/top
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Shirt
- Sneaker
- Bag
- Ankle Boot

## How It Works

1. Load the required libraries from PyTorch, Torchvision, and Matplotlib.
2. Set the training parameters:
   - batch size = `32`
   - learning rate = `0.001`
   - epochs = `7`
   - classes = `10`
3. Download and prepare the Fashion-MNIST training and test sets.
4. Show one example image from the training loader.
5. Replace the final classification layer of each pretrained model so it predicts 10 classes.
6. Train each model using:
   - `CrossEntropyLoss`
   - `Adam` optimizer
7. Evaluate each model on the test loader and print the final accuracy.

## Results

The notebook output records the following final accuracies:

- ResNet18: `94.03%`
- MobileNetV2: `93.13%`
- EfficientNet-B0: `94.09%`

Based on the saved output in the notebook, EfficientNet-B0 produced the highest reported accuracy in this run.

## Technologies Used

- Python
- PyTorch
- Torchvision
- Matplotlib
- Jupyter Notebook

## How to Run

This project is designed to be run as a Jupyter notebook. The saved notebook metadata also shows it was run in Google Colab with GPU enabled.

You can run it in:

- Google Colab
- Jupyter Notebook
- another notebook environment that supports PyTorch and Torchvision

1. Install the required Python packages used in the notebook if you are running it locally:

```bash
pip install torch torchvision matplotlib notebook
```

2. Open the notebook:

```bash
jupyter notebook pretrained.ipynb
```

3. Run the cells in order.

The dataset and pretrained model weights will be downloaded automatically the first time the notebook runs.
