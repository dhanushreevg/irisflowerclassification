# Iris Flower Classification – First Machine Learning Model

## Project Overview
This project implements an Iris Flower Classification system using Machine Learning. The goal is to predict the species of an Iris flower based on its sepal and petal measurements.

## Dataset
The project uses the Iris dataset from `sklearn.datasets.load_iris`.

- 150 flower samples
- 4 input features
- 3 flower species: Setosa, Versicolor, and Virginica

## Technologies Used
- Python
- Google Colab
- Pandas
- Matplotlib
- Scikit-learn

## Project Workflow
1. Loaded the Iris dataset.
2. Explored dataset shape, species counts, and summary statistics.
3. Visualized flower features using a scatter plot.
4. Split the dataset into 80% training data and 20% testing data.
5. Built a baseline model.
6. Trained K-Nearest Neighbors (KNN).
7. Trained a Decision Tree classifier.
8. Evaluated both models using accuracy and confusion matrices.

## Model Performance

| Model | Accuracy |
|---|---:|
| Baseline | 33.33% |
| KNN | 93.33% |
| Decision Tree | 93.33% |

Both KNN and Decision Tree achieved 93.33% accuracy on the test dataset.

## Conclusion
Both Machine Learning models performed significantly better than the baseline model. KNN and Decision Tree achieved the same accuracy, correctly classifying 28 out of 30 test samples. Their confusion matrices showed different classification errors. This project provided practical experience with the basic Machine Learning workflow, model training, and evaluation.

## How to Run
1. Download or clone this repository.
2. Open `iris_starter.ipynb` using Google Colab or Jupyter Notebook.
3. Run all cells from beginning to end to reproduce the results.

## Author
Created as part of the VirtualWorks Artificial Intelligence assignment.
