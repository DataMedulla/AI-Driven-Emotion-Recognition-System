# Real-Time Emotion Recognition System

## Overview

This project is a Real-Time Emotion Recognition System developed using Deep Learning, TensorFlow, Keras, and OpenCV.

The system detects human faces through a webcam and predicts emotions in real time.

---

## Features

* Real-time face detection using OpenCV
* Emotion classification using Convolutional Neural Networks (CNN)
* Detects seven emotions:

  * Angry
  * Disgust
  * Fear
  * Happy
  * Neutral
  * Sad
  * Surprise
* Live webcam-based emotion detection

---

## Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-Learn

---

## Dataset

FER-2013 (Facial Emotion Recognition Dataset)

Dataset Link:
https://www.kaggle.com/datasets/msambare/fer2013

---

## Project Structure

Emotion_Recognition_Project/

├── train_model.py

├── realtime_emotion.py

├── emotion_model.h5

├── README.md

├── requirements.txt

└── .gitignore

---

## Installation

### 1. Clone the repository

git clone <repository_url>

### 2. Create a virtual environment

python -m venv env

### 3. Activate the environment

Windows:

env\Scripts\activate

### 4. Install dependencies

pip install -r requirements.txt

### 5. Download the FER-2013 dataset and place it inside the dataset folder.

### 6. Train the model

python train_model.py

### 7. Run the project

python realtime_emotion.py

---

## Future Enhancements

* Multiple face detection
* Emotion history storage
* Streamlit web deployment
* Voice emotion recognition

---

## Author

Developed by DataMedula
