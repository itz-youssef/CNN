# CNN Experiments | CIFAR-10 Architecture & Optimization

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A controlled experimental notebook collection exploring how preprocessing, architecture, regularization, optimization and transfer learning affect image classification on CIFAR-10.

## Experiment map

| Study | Comparison |
|---|---|
| Data preprocessing | Raw pixels vs normalization vs standardization; augmentation |
| Architecture | Filter count and depth |
| Regularization | Dropout and early stopping |
| Optimization | Five optimizers; Adam learning-rate sensitivity |
| Evaluation | Confusion matrix, classification report and error analysis |
| Transfer learning | VGG16 feature extraction, fine-tuning and scratch training |

The complete [Assignment2 notebook](Assignment2.ipynb) records a selected CNN test accuracy of **79.78%** on the 10,000-image test split. The lowest reported class recalls were cat (54.8%), bird (66.4%) and dog (69.7%). Earlier iterations are available in [cnn-2-youssef.ipynb](cnn-2-youssef.ipynb) and [notebook93b3dc9e5a.ipynb](notebook93b3dc9e5a.ipynb).

The standard dataset comprises 50,000 train and 10,000 test images; the notebooks create a 40,000/10,000 train/validation partition.

## Reproduce the experiment

1. Clone this repository and open [`Assignment2.ipynb`](Assignment2.ipynb) in Jupyter or a hosted notebook environment.
2. Install the dependencies (prefer a fresh virtual environment):

   ```bash
   pip install tensorflow numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
3. Allow Keras to download CIFAR-10 and pretrained VGG16 weights. A GPU is recommended for repeated experiments.
4. Run the notebook from top to bottom.

## Interpretation and limitations

The results are saved notebook outputs, not a new execution. Some experiments select variants using test accuracy; reserve a final untouched test set for stronger comparisons.
