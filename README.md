# 🚦 Traffic Sign Classification using CNN

A Deep Learning project that classifies traffic signs using a Convolutional Neural Network (CNN). The model is trained on the German Traffic Sign Recognition Benchmark (GTSRB) dataset and can recognize **43 different traffic sign classes**.

---

## 📌 Overview

This project builds an image classification model using TensorFlow/Keras to automatically identify traffic signs from images. It includes data downloading, preprocessing, model training, evaluation, and visualization of results.

---

## ✨ Features

- Automatic download of the GTSRB dataset
- Image preprocessing and resizing
- Data augmentation using `ImageDataGenerator`
- CNN-based image classification
- Early Stopping and Learning Rate Scheduling
- Model evaluation using:
  - Accuracy
  - Confusion Matrix
  - Classification Report
- Training history visualization
- Sample prediction visualization
- Saves the trained model for future use

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Seaborn
- Scikit-learn
- PIL (Pillow)

---

## 📂 Dataset

**German Traffic Sign Recognition Benchmark (GTSRB)**

- 43 traffic sign classes
- Training and testing images
- Automatically downloaded by the notebook

Dataset Source:
https://benchmark.ini.rub.de/gtsrb_news.html

---

## 📁 Project Structure

```
.
├── A_I_Projectipynb.ipynb
├── traffic_sign_classifier_final.h5
├── README.md
└── gtsrb_data/
```

---

## ⚙️ Model Configuration

| Parameter | Value |
|-----------|-------|
| Image Size | 48 × 48 |
| Batch Size | 128 |
| Epochs | 100 |
| Classes | 43 |
| Optimizer | Adam |
| Learning Rate | 0.001 |

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/traffic-sign-classification.git
```

Move into the project directory

```bash
cd traffic-sign-classification
```

Install the required libraries

```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn opencv-python pillow
```

---

## ▶️ How to Run

Open the Jupyter Notebook

```bash
jupyter notebook
```

Run all cells in:

```
A_I_Projectipynb.ipynb
```

The notebook will:

1. Download the dataset
2. Extract the files
3. Preprocess images
4. Train the CNN model
5. Evaluate the model
6. Display graphs and confusion matrix
7. Save the trained model

---

## 📊 Output

The notebook generates:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Confusion Matrix
- Classification Report
- Sample Predictions
- Saved model (`traffic_sign_classifier_final.h5`)

---

## 📈 Future Improvements

- Transfer Learning (ResNet, EfficientNet, MobileNet)
- Real-time traffic sign detection using webcam
- Flask/FastAPI web application
- Mobile deployment using TensorFlow Lite
- Model optimization for embedded devices

---

## 🎯 Applications

- Autonomous Vehicles
- Driver Assistance Systems (ADAS)
- Smart Transportation
- Traffic Monitoring
- Road Safety Systems

---

## 👨‍💻 Author

**Sagar Dutta**

B.Tech Computer Science & System Engineering

---

## 📜 License

This project is developed for educational and learning purposes.
