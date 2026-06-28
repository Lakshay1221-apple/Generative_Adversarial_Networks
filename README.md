# CelebA GAN

This folder contains a Jupyter notebook for training a basic Generative Adversarial Network (GAN) on the CelebA face image dataset.

## Project Contents

- `GAN.ipynb` - Main notebook with dataset loading, preprocessing, model definitions, and GAN training.
- `list_attr_celeba.csv` - CelebA attribute labels.
- `list_bbox_celeba.csv` - CelebA bounding box metadata.
- `list_eval_partition.csv` - CelebA train/validation/test split metadata.
- `list_landmarks_align_celeba.csv` - CelebA facial landmark metadata.
- `img_align_celeba/` - Local CelebA aligned image directory, if present.

## Requirements

Install the main Python dependencies before running the notebook:

```bash
pip install torch torchvision pandas pillow kagglehub jupyter
```

For GPU training, install the PyTorch build that matches your CUDA version from the official PyTorch installation guide.

## How to Run

1. Open `GAN.ipynb` in Jupyter, Google Colab, or Kaggle.
2. Make sure the CelebA image directory path matches your environment.
3. Run the cells in order.
4. Monitor discriminator and generator losses during training.

The notebook currently expects the Kaggle dataset layout:

```text
/kaggle/input/celeba-dataset/
```

If running locally, update the CSV and image paths in the notebook to point to files inside this folder.

## Notes

The current GAN architecture is intentionally simple and fully connected. It is useful for learning the adversarial training workflow, but image quality can be improved by replacing it with a convolutional DCGAN-style generator and discriminator.
