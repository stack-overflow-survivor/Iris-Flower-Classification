# Iris Flower Classification

Explores and classifies iris flowers by species in a Python notebook using the iris dataset.

**Status:** Notebook analysis | **Stack:** Python, Pandas, scikit learn

[What It Does](#what-it-does) · [Project Structure](#project-structure) · [Results In The Notebook](#results-in-the-notebook) · [How To Run](#how-to-run) · [Notes And Limits](#notes-and-limits)

## What It Does

This notebook explores the iris dataset and trains classifiers to predict flower species from sepal and petal measurements. The dataset in this repository holds 150 flowers with 50 each of setosa, versicolor, and virginica.

* **Exploration**: Summary statistics, box plots, density plots, violin plots, a pair plot, and a correlation heat map compare the four measurements across species
* **Classification**: Logistic regression, a support vector machine, k nearest neighbours, Gaussian naive Bayes, and a decision tree are trained on a 75 percent split
* **Evaluation**: Accuracy scores, a confusion matrix, and a classification report are recorded for the test split of 38 flowers

## Project Structure

* **`Iris_flower_classification.ipynb`**: The full analysis notebook with recorded outputs and charts
* **`iris.csv`**: The iris dataset used by the notebook
* **`README.md`**: This file

## Results In The Notebook

The table below copies the test accuracy values recorded in the notebook output for the models that saved a score.

| Model | Test accuracy |
| --- | --- |
| Logistic regression | 0.974 |
| K nearest neighbours | 0.974 |
| Gaussian naive Bayes | 1.000 |
| Decision tree | 0.974 |

## How To Run

Install the libraries the notebook imports.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Then open the notebook in Jupyter. The loading cell points at a local Downloads folder, so update that path to the `iris.csv` file in this repository before running the cells.

## Notes And Limits

* **Single split**: Scores come from one small test split, and the split sets no random seed, so values will vary between runs
* **Summary cell cut**: A hand typed summary table in the notebook disagrees with the recorded outputs, so only the recorded outputs are quoted here

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
