# Phishing Email Detection Model

## Overview

This project is a Machine Learning-based Phishing Email Detection System developed using Python and Scikit-learn. The model analyzes email content and classifies emails as either **Phishing** or **Safe (Legitimate)**.

## Features

* Email text preprocessing
* Feature extraction using TF-IDF Vectorization
* Machine Learning classification using Scikit-learn
* Detection of phishing and legitimate emails
* Accuracy evaluation
* Confusion Matrix generation

## Technologies Used

* Python
* Pandas
* Scikit-learn
* NumPy
* TF-IDF Vectorizer

## Dataset

The dataset contains phishing and legitimate email samples used for training and testing the model.

### Dataset Format

| Email Text                           | Label    |
| ------------------------------------ | -------- |
| Verify your bank account immediately | Phishing |
| Meeting scheduled for tomorrow       | Safe     |

## Project Workflow

1. Load the email dataset
2. Preprocess email text
3. Convert text into numerical features using TF-IDF
4. Split data into training and testing sets
5. Train the Machine Learning model
6. Predict email categories
7. Evaluate performance using accuracy and confusion matrix

## Output

The model classifies emails as:

* Phishing
* Safe

It also displays:

* Accuracy Score
* Confusion Matrix

## Future Improvements

* URL analysis
* Attachment scanning
* Real-time email detection
* Deep Learning integration

## Author

Lucky Rajput
