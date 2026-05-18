# Handwritten Digit Recognition with PCA and K-Means

This repository contains a Python notebook for analyzing and classifying handwritten digit images using numerical linear algebra and K-Means clustering.

The project was developed as part of a university programming assignment and has been cleaned up for portfolio purposes.

## Overview

The notebook explores handwritten digit data by computing average digit images, variance images, singular values and low-dimensional projections. It then uses K-Means clustering for digit classification experiments.

The project combines ideas from numerical mathematics, dimensionality reduction and machine learning.

## Methods

The notebook includes:

- loading and preprocessing handwritten digit image data
- computation of mean images and variance images
- singular value decomposition
- PCA-style low-dimensional projections
- visualization of projected digit data
- K-Means clustering for digit classification

## Technologies

- Python
- NumPy
- SciPy
- Matplotlib
- scikit-learn
- Jupyter Notebook

## Repository Structure

```text
digit-recognition-pca-kmeans/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── digit-recognition-pca-kmeans.ipynb
└── data/
    └── README.md
```

## Requirements

Install the required Python packages with:

```bash
pip install -r requirements.txt
```

## Data

The notebook expects MNIST-style handwritten digit data files in the `data/` folder.

Expected files may include:

```text
data/train-images-idx3-ubyte
data/train-labels-idx1-ubyte
data/t10k-images-idx3-ubyte
data/t10k-labels-idx1-ubyte
```

If the data files are not included in this repository, place them in the `data/` folder before running the notebook.

## How to Run

Start Jupyter Notebook from the project folder:

```bash
jupyter notebook
```

Then open:

```text
notebooks/digit-recognition-pca-kmeans.ipynb
```

## Notes

This repository focuses on the numerical and machine-learning aspects of the project. It does not include the full original assignment text.

## Topics

- handwritten digit recognition
- PCA
- K-Means clustering
- numerical linear algebra
- dimensionality reduction
- machine learning
- scientific computing with Python
