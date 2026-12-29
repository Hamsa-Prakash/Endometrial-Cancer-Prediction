# Endometrial Cancer and Grade Prediction

An academic project exploring image-based classification of endometrial tissue using a Convolutional Neural Network (CNN), image preprocessing with OpenCV, and a Flask web interface.

> **Academic/research use only.** This project is not a medical device and must not be used to diagnose, screen, or guide treatment. Model outputs are experimental and require validation by qualified clinicians using appropriately governed data.

## Highlights

- CNN-based four-class image classification workflow.
- Image preprocessing and segmentation demonstrations using OpenCV and scikit-image.
- Flask application with HTML templates.
- Training and evaluation notebook with confusion-matrix and performance visualizations.

## Technology stack

Python, Flask, TensorFlow/Keras, CNN, OpenCV, NumPy, scikit-learn, scikit-image, Matplotlib, SQLite, HTML, CSS, Bootstrap.

## Repository structure

```text
Endometrial-Cancer-Prediction/
├── app.py
├── Convolutional_Neural_Network.h5
├── ConvolutionalNeuralNetwork_ModelTraining.ipynb
├── requirements.txt
├── templates/
├── static/
└── test/
```

## Setup

1. Install Python (use a TensorFlow-compatible Python version for the installed TensorFlow release).
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Add only images that you are authorized to use to the `test/` directory. The original dataset and test images are intentionally not included in this repository package.
5. Run the Flask application:

   ```bash
   python app.py
   ```

6. Open `http://127.0.0.1:5000` in your browser.

## Model and dataset notes

The trained model file is included. The original training dataset is not included; use an authorized dataset and ensure its class-folder ordering matches the model's training labels. The application currently contains legacy local-path and authentication/database implementation details that should be reviewed and updated before deployment or use with real users.

## Privacy and security

- Local SQLite database files are excluded from version control.
- Dataset and uploaded image files are excluded by `.gitignore`.
- Do not commit patient information, credentials, private datasets, or identifiable images.
- Do not deploy this academic prototype with real user accounts until authentication, password hashing, input validation, upload validation, and database handling have been reviewed and secured.

## Disclaimer

This repository documents an academic machine-learning prototype. It does not establish clinical accuracy, safety, or regulatory approval. Never rely on its predictions for medical decisions.
