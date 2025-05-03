# MEGNet Training Pipeline

This repository contains a training pipeline for the Materials Graph Network (MEGNet), a graph-based deep learning model for predicting material properties. The pipeline processes crystal structure data, trains the MEGNet model, and evaluates its performance.

## Project Structure

- **`MEGNET.ipynb`**: The main Jupyter notebook containing the training pipeline.
- **`megnet_model.pth`**: The saved model weights after training.
- **`data/`**: Directory containing raw and processed datasets.
  - **`raw/`**: Contains `.extxyz` files with crystal structure data.
  - **`processed/`**: Contains preprocessed data files used for training.

## Requirements

The project uses the following Python libraries:
- `torch`
- `torch_geometric`
- `torch_scatter`
- `ase`
- `matplotlib`
- `numpy`


## References
- https://github.com/Fung-Lab/MatDeepLearn
- https://github.com/materialsvirtuallab/megnet
