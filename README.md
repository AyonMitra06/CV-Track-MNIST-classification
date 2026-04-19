# MNIST Image Classification - CV Track

## Overview
This project focuses on building an image classification model capable of accurately identifying visual patterns under non-ideal conditions. The objective is to improve the robustness and generalization of a baseline model trained on a modified MNIST dataset (`mnist_modified.npz`) through thoughtful design choices and fine-tuning.

## Necessary Files
**⚠️ Important Note:** Both Jupyter Notebook files are strictly necessary to understand and replicate the full scope of experiments, model architectures, and ensemble learning implemented in this project.

* **`Actual MNIST_notebook.ipynb`**: Contains the initial data loading, baseline model evaluation, and the first set of experiments (such as increasing epochs and analyzing initial loss/accuracy curves).
* **`Actual MNIST_notebook part2 .ipynb`**: Contains the advanced training techniques, implementation of the custom denoising algorithm, and the final ensemble learning models.
* **`CV Track MNIST Image Classification.pdf`**: The detailed project report documenting the problem statement, baseline analysis, experiments, and final results.
* **`mnist_modified.npz`**: The dataset required to run the notebooks (must be placed in the working directory).

## Techniques Implemented
To improve upon the baseline validation accuracy of 87.42%, the following strategies were systematically applied:
1. **Architectural Changes**: Added an extra hidden layer to stabilize training, ensuring the network does not jump directly from 128 neurons to 10 neurons.
2. **Optimization Strategies**: Implemented Learning Rate (LR) Schedulers and Early Stopping to prevent overfitting.
3. **Data Preprocessing**: Applied a custom denoising algorithm and data augmentations to improve robustness against variations in input quality.
4. **Ensemble Learning**: Combined multiple models to yield more reliable predictions, pushing the final accuracy higher.

## Results
* **Baseline Validation Accuracy**: 87.42% (with 62.03% validation loss)
* **Optimized Single Model Validation Accuracy**: ~92.0%
* **Final Ensemble Validation Accuracy**: 92.57%

## How to Run
1. Ensure Python 3 is installed along with `numpy` and `tensorflow`.
2. Place the `mnist_modified.npz` dataset file in the same directory as the notebooks.
3. Open `Actual MNIST_notebook.ipynb` in Jupyter Notebook or Google Colab and execute the cells sequentially.
4. Open `Actual MNIST_notebook part2 .ipynb` and execute the cells sequentially to view the final ensemble models and advanced preprocessing steps.
