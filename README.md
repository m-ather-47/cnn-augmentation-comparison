# CIFAR-10 CNN Augmentation Comparison

This notebook compares training a simple CNN on:
- 10 original CIFAR-10 images (one per class)
- an augmented dataset generated from those 10 images

## Files
- `cifar10-cnn-augmentation-comparison.ipynb`
- `cifar10-cnn-10-sample-baseline-vs-augmented.ipynb`

## Description
The notebook demonstrates how data augmentation can improve model performance when training with a very small dataset. It uses rotation, translation, and zoom transformations to expand the training set.

## How to run
1. Open the notebook in Google Colab or Jupyter.
2. Install required libraries if needed: `tensorflow`, `numpy`, `matplotlib`.
3. Run cells sequentially.

## Notes
- The notebook saves generated images to `/content/original_10_images` and `/content/augmented_images` when run in Colab.
- Training is performed on a small dataset, so results may vary between runs.
