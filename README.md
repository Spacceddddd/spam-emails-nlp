# Spam Email Classifier

A machine learning project that classifies emails as spam or legitimate (ham) using scikit-learn's SGDClassifier with text vectorization.

## Project Overview

This project builds a spam email detection system using:
- **Text Preprocessing**: Removes headers, converts to lowercase, removes punctuation, and normalizes URLs and numbers
- **Feature Extraction**: Uses CountVectorizer to convert email text into numerical features
- **Classification**: SGDClassifier for binary classification (spam vs. ham)
- **Model Optimization**: GridSearchCV to find optimal hyperparameters

## Dataset

The project uses email data organized into two folders:
- `spam/` - Spam emails (label: 1)
- `ham/` - Legitimate emails (label: 0)

## Features

- **Email Preprocessing Pipeline**
  - Optional header removal using email parsing
  - Lowercase conversion for consistency
  - Punctuation removal
  - URL normalization (replaces URLs with "URL" token)
  - Number normalization (replaces numbers with "NUMBER" token)
  - Handles Unicode decode errors gracefully

- **Model Pipeline**
  - CountVectorizer with n-gram support
  - SGDClassifier with configurable loss functions
  - Cross-validation for robust evaluation
  - Precision-Recall curve analysis
  - Threshold optimization for balancing precision and recall

## Installation

1. Clone this repository
2. Install required packages:
```bash
pip install -r requirements.txt
```

## Usage

1. Update the `folder` path in the notebook to point to your email dataset
2. Run the preprocessing cell to load and preprocess emails
3. Execute the model training pipeline with GridSearchCV
4. Evaluate model performance using the classification report and precision-recall curves

### Key Parameters

The preprocessing function accepts:
- `headers` (bool): Remove email headers
- `Lowercase` (bool): Convert text to lowercase
- `removepunctuation` (bool): Remove punctuation marks
- `replaceurls` (bool): Replace URLs with "URL" token
- `replacenumbers` (bool): Replace numbers with "NUMBER" token

## Results

- Model is evaluated using F1 score (harmonic mean of precision and recall)
- Precision-recall curves help identify optimal decision thresholds
- Separate evaluation on training and test sets

## Dependencies

- numpy
- pandas
- scikit-learn
- email (Python standard library)
- pathlib (Python standard library)
- string (Python standard library)
- re (Python standard library)
- matplotlib

## Files

- `spamemails-HS-SLDP93H24-2.ipynb` - Main Jupyter notebook with full pipeline
- `requirements.txt` - Python package dependencies

## Author

Created as part of machine learning coursework

## License

MIT License
