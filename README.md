# 🤟 Sign Language Recognition

A machine learning project for recognizing American Sign Language (ASL) using deep learning and computer vision. Features CNN-based models trained on hand gesture datasets for real-time sign language translation.

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square)

---

## 📋 Overview

This project implements multiple approaches to sign language recognition:

- **CNN-based Classification** — Convolutional Neural Networks for gesture recognition
- **Histogram-based Detection** — Hand color histogram matching with OpenCV
- **PyTorch Implementation** — Deep learning model using PyTorch framework

---

## ✨ Features

- Real-time hand gesture detection using webcam
- Pre-trained CNN model for ASL alphabet recognition
- Region of Interest (ROI) extraction for hand isolation
- Multiple model implementations (TensorFlow & PyTorch)
- Histogram-based color matching for hand detection
- Jupyter notebooks for experimentation and training

---

## 🚀 Quick Start

### Prerequisites

```bash
pip install -r Sign-Language-Recognition-master/requirements.txt
```

Required packages include:
- TensorFlow / Keras
- PyTorch
- OpenCV
- NumPy
- Matplotlib

### Running the Models

**Option 1: Jupyter Notebook**
Open the notebooks in the `Sign-Language-Recognition-master` folder:
- `ASL.ipynb` — Basic ASL recognition
- `ASL2.ipynb` — Enhanced ASL model
- `ASLwithCNN.ipynb` — CNN-based implementation
- `sign_language_pytorch.ipynb` — PyTorch version

**Option 2: Python Scripts**
```bash
# Run the CNN model
cd Sign-Language-Recognition-master
python cnn.py

# Run histogram-based detection
python HandHisto.py

# Run OpenCV-based detection
python opencv.py

# Run ISL (Indian Sign Language) model
python ISL.py
```

---

## 📦 Project Structure

```
-Sign-Language-Recognition/
├── LICENSE                          # Apache 2.0 License
└── Sign-Language-Recognition-master/
    ├── ASL.ipynb                    # Basic ASL notebook
    ├── ASL2.ipynb                   # Enhanced ASL notebook
    ├── ASLwithCNN.ipynb             # CNN implementation
    ├── sign_language_pytorch.ipynb  # PyTorch version
    ├── cnn.py                       # CNN model script
    ├── HandHisto.py                 # Hand histogram matching
    ├── opencv.py                    # OpenCV detection
    ├── ISL.py                       # Indian Sign Language
    ├── ROIinOpenCV.py               # Region of Interest
    ├── CNNmodel.h5                  # Pre-trained CNN model
    ├── model.h5                     # Trained model weights
    ├── model_weights.h5             # Additional weights
    ├── islpaper.pdf                 # Research paper reference
    ├── requirements.txt             # Python dependencies
    └── README.md                    # Original readme
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.8+ |
| Deep Learning | TensorFlow 2.x, PyTorch |
| Computer Vision | OpenCV |
| Notebook | Jupyter |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib |

---

## 🎯 Model Performance

The CNN model is trained to recognize ASL alphabet gestures (A-Z) with high accuracy. The pre-trained model (`CNNmodel.h5`) can be loaded directly for inference without retraining.

---

## 📖 Usage

### Loading the Pre-trained Model

```python
from tensorflow.keras.models import load_model

# Load the CNN model
model = load_model('Sign-Language-Recognition-master/CNNmodel.h5')

# Make predictions
predictions = model.predict(preprocessed_images)
```

### Real-time Detection

```python
import cv2

# Run OpenCV-based real-time detection
# See opencv.py for implementation
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Improve model accuracy
- Add support for more sign languages
- Enhance real-time detection performance
- Improve documentation

---

## 📄 License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- ASL dataset providers
- TensorFlow and PyTorch communities
- OpenCV developers

---

**Built for making sign language accessible through technology.**
