# PARAFAC Decomposition - Kinetic Fluorescence Dataset

Practical work on PARAFAC (CP) tensor decomposition with TensorLy, applied to the kinetic fluorescence dataset X60t (Nikolajsen et al., Analytica Chimica Acta, 2003).

The data is a four-way tensor of 64 measurements x 12 emission wavelengths x 10 excitation wavelengths x 60 time points.

## Contents

- `Tensor_decomposition_exercise.pdf`: assignment
- `Tensor_decomposition.ipynb`: notebook with the code, figures and comments

## What the notebook covers

1. Loading the dataset and showing the tensor dimensions
2. Implementation of `rank_one_tensor` and `reconstruct` for a 4-way tensor
3. PARAFAC with rank 2, run 30 times
4. Choice of the best model based on the reconstruction error
5. Factors of the best model for the four modes
6. PCA of the concentration factors
7. K-means clustering (K = 2) on the PCA components

## Running it

The notebook runs in Jupyter or Google Colab. It needs `tensorly`, `numpy`, `matplotlib` and `scikit-learn`. The first cell installs TensorLy.
