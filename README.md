# 😊 Real-Time Facial Emotion Recognition using CNN

## 📌 Project Overview

This project implements a **Facial Emotion Recognition System** using Convolutional Neural Networks (CNN). It identifies human facial expressions and classifies them into five emotion categories using deep learning.

The system is designed to recognize emotions from facial images and perform real-time emotion prediction through a webcam using OpenCV.

## 🎯 Emotion Categories

The model recognizes five different emotions:

- 😠 Angry
- 😊 Happy
- 😐 Neutral
- 😢 Sad
- 😲 Surprise

## ✨ Features

- Facial emotion classification using CNN.
- Image preprocessing and normalization.
- Grayscale facial image processing.
- Face detection using OpenCV Haar Cascade.
- Real-time webcam-based emotion prediction.
- Saved CNN architecture and trained weights for model reuse.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| OpenCV | Face detection and webcam processing |
| NumPy | Numerical operations |
| Jupyter Notebook | Model development and experimentation |

## 🧠 Model Architecture

The project uses a Convolutional Neural Network (CNN) with:

1. Convolutional layers for feature extraction.
2. ReLU activation functions.
3. Max Pooling layers for dimensionality reduction.
4. Flatten layer to convert feature maps into a vector.
5. Dense layer for classification.
6. Softmax output layer for predicting five emotion classes.

**Input Image Size:** 48 × 48 pixels  
**Image Format:** Grayscale  
**Output Classes:** 5 emotions

## 📂 Project Structure

```text
Emotional_recognization_CNN/
│
├── Emotion_recognition.ipynb
├── cam.ipynb
├── modelGG.json
├── model1GG.weights.h5
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/SWETHA-DHAVALA/Emotional_recognization_CNN.git
```

Navigate into the project folder:

```bash
cd Emotional_recognization_CNN
```

Install the required libraries:

```bash
pip install tensorflow opencv-python numpy matplotlib
```

## 🚀 How to Run

### Step 1: Train the CNN Model

1. Open `Emotion_recognition.ipynb` in Jupyter Notebook.
2. Configure the dataset folder paths.
3. Organize facial images into the five emotion categories.
4. Run the notebook cells to preprocess images and train the CNN.
5. Save the model architecture and weights.

### Step 2: Run Real-Time Emotion Recognition

1. Open `cam.ipynb`.
2. Ensure `modelGG.json` and `model1GG.weights.h5` are available.
3. Check that the model file paths are correctly configured.
4. Run the notebook cells.
5. Allow webcam access.
6. Observe the predicted emotion through the webcam feed.

## 📊 Dataset

The training notebook uses facial expression images organized into five classes:

- Angry
- Happy
- Neutral
- Sad
- Surprise

Images are resized to 48 × 48 pixels and converted to grayscale before being passed to the CNN model.

## 📚 Learning Outcomes

Through this project, I explored:

- Fundamentals of Deep Learning.
- Convolutional Neural Networks.
- Image preprocessing and classification.
- TensorFlow and Keras model development.
- OpenCV-based face detection.
- Real-time computer vision applications.
- Saving and loading trained deep learning models.

## 🔮 Future Improvements

- Improve model accuracy with better training and validation.
- Add more emotion categories.
- Develop a graphical user interface.
- Display emotion confidence scores.
- Build a web-based emotion recognition application.
- Optimize the model for faster real-time predictions.

## 👩‍💻 Author

**Swetha Dhavala**

GitHub: [SWETHA-DHAVALA](https://github.com/SWETHA-DHAVALA)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Keep Learning. Keep Building. Keep Innovating.** 🚀
