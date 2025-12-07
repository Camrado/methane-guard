# Methane Guard - ML

**Methane Guard ML** is the core machine learning component of the Methane Guard system, dedicated to the **semantic segmentation of methane plumes** using hyperspectral satellite data. It leverages advanced deep learning models to identify and map methane leaks with high precision.

## Overview

This module provides an end-to-end pipeline for processing hyperspectral imagery (e.g., from AVIRIS, Sentinel-5P), training segmentation models, and running inference. It is built on top of **PyTorch**, **PyTorch Lightning**, and **Hydra** for flexible configuration and robust training management.

## Key Features

*   **Hyperspectral Data Support**: Specialized handling for multi-band satellite imagery.
*   **Semantic Segmentation**: Implements state-of-the-art architectures (U-Net, DeepLab, etc.) via `segmentation_models_pytorch`.
*   **Configurable Training**: Uses Hydra for easy management of hyperparameters, datasets, and model architectures.
*   **Reproducibility**: Integrated with PyTorch Lightning for structured training loops and logging.
*   **Experiment Tracking**: Support for Weights & Biases (wandb) logging.

## Installation

1.  **Prerequisites**:
    - Python 3.8+
    - CUDA-enabled GPU (recommended for training)

2.  **Install Dependencies**:
    Navigate to the `ML` directory and install the required packages:
    ```bash
    pip install -r requirements.txt
    ```
    *Note: You may also need to install the package itself in editable mode:*
    ```bash
    pip install -e .
    ```

## Usage

### Training a Model

To start a training experiment, use the `train.py` script located in the `scripts` folder. You can override configurations from the command line.

```bash
python scripts/train.py
```

To run with a specific configuration or override parameters:
```bash
python scripts/train.py experiment=my_experiment model.lr=0.001
```

### Preprocessing

Data preprocessing scripts are located in `scripts/preprocessing`. These are used to prepare raw satellite data for training.

```bash
python scripts/preprocessing/prepare_data.py --input_dir /path/to/raw --output_dir /path/to/processed
```
*(Check specific script arguments for details)*

## Project Structure

```
ML/
├── src/                # Source code for the package
│   ├── models/         # Model definitions and headers
│   ├── preprocessing/  # Data loading and transformation logic
│   ├── dataset.py      # PyTorch Dataset implementations
│   └── utils.py        # Helper functions
├── scripts/            # Executable scripts
│   ├── train.py        # Main training entry point
│   └── preprocessing/  # Data preparation scripts
├── configs/            # Hydra configuration files (.yaml)
├── notebooks/          # ISO/Jupyter notebooks for exploration and analysis
├── requirements.txt    # Python dependencies
└── setup.py            # Package installation script
```

## Credits

Based on work by **Vit Rutzicka** and **Gonzalo Mateo-Garcia**.
*   **Authors**: Vit Rutzicka, Gonzalo Mateo-Garcia
*   **Description**: Semantic segmentation of methane plumes with hyperspectral machine learning models.
