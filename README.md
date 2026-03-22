# 🖼️ Image Classifier using Deep Learning

## 📌 Overview

This project is a **Deep Learning based web application** that classifies images into different categories.

It uses a Convolutional Neural Network (CNN) trained on custom image datasets and provides real-time predictions through an interactive web interface.

---

## 🚀 Features

* 🖼️ Upload image and get predicted class
* 🤖 Deep Learning model (CNN)
* ⚡ Fast and accurate predictions
* 🌐 Interactive UI using Gradio
* 📊 Training vs Validation accuracy visualization
* 📁 Supports multiple image categories

---

## 🛠️ Tech Stack

* Python 🐍
* TensorFlow / Keras
* NumPy
* Matplotlib
* Gradio (Web Interface)

---

## 📂 Project Structure

```id="f1k9as"
image-classifier/
│
├── ImageDataset/
│   ├── class1/
│   ├── class2/
│   └── ...
│
├── model.h5
├── class_names.json
├── app.py / main.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash id="r7k2pl"
git clone https://github.com/YOUR_USERNAME/image-classifier.git
cd image-classifier
```

### 2️⃣ Install dependencies

```bash id="p3x8lm"
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash id="9dj3ks"
python app.py
```

Or if using Gradio:

```bash id="l2m8qn"
python main.py
```

Then open the generated link in your browser 🌐

---

## 📊 Model Details

* Images resized to **128x128 pixels**
* Pixel values normalized (0–1 range)
* CNN architecture used:

  * Conv2D + MaxPooling layers
  * Fully connected Dense layers
* Softmax activation for multi-class classification
* Trained using **categorical crossentropy loss**

---

## 🧠 How It Works

1. Load dataset from directory structure
2. Apply ImageDataGenerator for preprocessing
3. Train CNN model on training data
4. Validate model performance
5. Predict class for new uploaded image

---

## 📈 Training Visualization

* Training Accuracy vs Validation Accuracy plotted using Matplotlib

---

## 👨‍💻 Author

**Shubham Maurya**


