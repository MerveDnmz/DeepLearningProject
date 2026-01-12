# SealExample3 Project

## Overview
The SealExample3 project implements machine learning models using the SEAL library for homomorphic encryption. This ensures data privacy while allowing for model training and evaluation. The project includes implementations of logistic regression and a neural network, both designed to work with encrypted data.

## Project Structure
```
SealExample3
├── src
│   ├── LogisticRegression_WithSeal.py  # Implements logistic regression with SEAL
│   ├── NeuralNetwork_WithSeal.py        # Implements a neural network with SEAL
│   ├── utils
│   │   ├── encryption.py                 # Utility functions for encryption and decryption
│   │   └── preprocessing.py              # Utility functions for data preprocessing
├── data
│   └── dataset.csv                       # Dataset used for training and testing
├── models
│   └── trained_model.h5                  # Trained neural network model
├── requirements.txt                      # Project dependencies
├── README.md                             # Project documentation
└── .gitignore                            # Files to ignore in Git
```

## Installation
To set up the project, clone the repository and install the required dependencies:

```bash
pip install -r requirements.txt
```

## Usage
1. **Data Preparation**: Ensure that the dataset is in the `data` directory and is formatted correctly for machine learning tasks.
2. **Run Logistic Regression**: Execute the `LogisticRegression_WithSeal.py` script to train and evaluate the logistic regression model using encrypted data.
3. **Run Neural Network**: Execute the `NeuralNetwork_WithSeal.py` script to train and evaluate the neural network model using encrypted data.

## Features
- **Homomorphic Encryption**: Utilizes the SEAL library to encrypt data, allowing computations on encrypted data without compromising privacy.
- **Logistic Regression**: Implements logistic regression for binary classification tasks.
- **Neural Network**: A neural network implementation for potentially higher accuracy on complex datasets.

## Future Work
- Improve the neural network architecture to achieve higher accuracy (80% or 90%).
- Explore additional machine learning algorithms and techniques for better performance.
- Enhance data preprocessing methods to handle various data types and missing values more effectively.

## License
This project is licensed under the MIT License - see the LICENSE file for details.