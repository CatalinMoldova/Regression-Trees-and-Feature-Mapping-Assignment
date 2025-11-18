# Regression-Trees-and-Feature-Mapping-Assignment

Overview
The assignment focuses on reconstructing missing grayscale image data by treating pixel interpolation as a supervised regression problem.

Several models—Random Forest, Gradient Boosting, AdaBoost, and 2-D Gaussian kernel map regression—are used and compared for their effectiveness on the task.

Additional tasks include cross-validation, hyperparameter optimization, and the application of feature maps (Generalized ReLU) on synthetic datasets and Brownian-motion paths.

Instructions
The assignment is intended for execution in a Jupyter or Colab notebook environment.

Make sure the original einstein.jpg image is present in the same working directory.

Start by running initial setup (imports, reading and subsampling the image).

Progress through notebook sections corresponding to problem parts (A, B, etc.).

Main Sections
Data Preparation: Import the grayscale image, mask data to simulate missing pixels, and construct training & testing matrices.​

Model Training: Fit RandomForest, GradientBoosting, and AdaBoost regressors on the data to reconstruct missing pixels. Feature map regression with a 2-D Gaussian kernel is also performed.

Evaluation: Visualize reconstructed images, compare performances using MSE both with default and cross-validated parameters.

Feature Map Regression: Implement a Generalized ReLU feature map and apply to:

Periodic synthetic data

Polynomial synthetic data

1-D Brownian-motion path reconstruction, tuning parameters for best fit

Usage
Open the notebook version of this assignment (the original .ipynb) in Colab/Jupyter.

Run code cells sequentially for each problem section.

Ensure all dependencies are installed (scikit-learn, numpy, matplotlib, PIL).

Adjust parameters or experiment further as indicated in the task notes.

Results
The Random Forest model generally yielded the lowest mean squared error in the image task, outperforming GradientBoosting and AdaBoost in most cases.

Feature map regression techniques were compared across multiple toy datasets and for Brownian-motion paths, including hyperparameter tuning.​

Requirements
Python (>=3.7)

scikit-learn, numpy, matplotlib, PIL, scipy

Jupyter Notebook or Google Colab environment

Author
Catalin Botezat (cb5330)
