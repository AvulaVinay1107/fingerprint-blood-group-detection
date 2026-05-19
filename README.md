# 🩸 Fingerprint Blood Group Detection using Deep Learning

An AI-powered non-invasive blood group detection system that predicts human blood groups using fingerprint images and Deep Learning techniques. This project combines Computer Vision, CNN architectures, and Transfer Learning to create an intelligent healthcare-oriented classification system.

> 🎓 Developed as a B.Tech Final Year Major Project (4-2 Semester)

---

# 📌 Overview

Traditional blood group detection requires invasive laboratory testing.  
This project proposes a non-invasive alternative using fingerprint image analysis and Deep Learning.

The system analyzes fingerprint ridge patterns and predicts one of the 8 blood groups using:

- Convolutional Neural Networks (CNN)
- MobileNetV2 Transfer Learning
- Image preprocessing and augmentation
- Flask web deployment

---

# 🚀 Features

✅ Fingerprint-based blood group prediction  
✅ Deep Learning classification using CNN  
✅ MobileNetV2 transfer learning model  
✅ CLAHE image enhancement preprocessing  
✅ Real-time prediction through Flask web app  
✅ Confusion matrix and performance visualization  
✅ Multi-class classification for 8 blood groups  
✅ Easy-to-use web interface  

---

# 🧠 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core Programming |
| TensorFlow / Keras | Deep Learning |
| OpenCV | Image Processing |
| Flask | Web Deployment |
| NumPy | Numerical Operations |
| Matplotlib | Visualization |
| MobileNetV2 | Transfer Learning |
| CNN | Classification Model |

---

# 🏗️ Project Architecture

```text
Fingerprint Image
        ↓
Image Preprocessing
        ↓
CLAHE Enhancement
        ↓
Feature Extraction
        ↓
CNN / MobileNetV2 Model
        ↓
Blood Group Prediction
        ↓
Flask Web Interface
```

---

# 📂 Project Structure

```text
fingerprint-blood-group-detection/
│
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   └── inference.py
│
├── templates/
│   └── index.html
│
├── static/
│
├── dataset/
│   ├── A+/
│   ├── A-/
│   ├── B+/
│   ├── B-/
│   ├── AB+/
│   ├── AB-/
│   ├── O+/
│   └── O-/
│
├── models/
│
├── screenshots/
│
├── setup_dataset.py
├── train.py
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 📊 Dataset Information

Dataset contains fingerprint images categorized into:

- A+
- A-
- B+
- B-
- AB+
- AB-
- O+
- O-

### Dataset Source

Kaggle Fingerprint Blood Group Dataset

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/fingerprint-blood-group-detection.git

cd fingerprint-blood-group-detection
```

---

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 📥 Dataset Setup

## Option 1 — Automatic Setup

```bash
python setup_dataset.py
```

---

## Option 2 — Manual Setup

1. Download dataset from Kaggle
2. Extract dataset
3. Place folders inside `dataset/`
4. Verify using:

```bash
python setup_dataset.py
```

---

# 🏋️ Model Training

## MobileNetV2 Model (Recommended)

```bash
python train.py --model mobilenet --epochs 30
```

---

## Paper CNN Model

```bash
python train.py --model paper --epochs 30
```

---

# 🌐 Run Flask Web Application

```bash
python app.py
```

Open browser:

```text
http://127.0.0.1:5000
```

---

# 📈 Model Performance

| Model | Validation Accuracy | Generalization |
|---|---|---|
| Paper CNN | ~80% | Good |
| MobileNetV2 | ~85%+ | Excellent |

---

# 🔬 How the System Works

### 1. Image Acquisition
Fingerprint image is uploaded through web interface.

### 2. Image Preprocessing
- CLAHE enhancement
- Noise reduction
- Normalization
- Resizing to 256×256

### 3. Data Augmentation
- Rotation
- Flipping
- Zoom
- Brightness adjustments

### 4. Feature Extraction
CNN extracts fingerprint ridge and minutiae features.

### 5. Classification
Softmax layer predicts one of 8 blood groups.

---

# 📷 Screenshots

## Home Page
Add screenshot here

## Prediction Output
Add screenshot here

## Training Accuracy Graph
Add screenshot here

---

# 📊 Output Files

Training generates:

```text
models/
├── best_cnn.keras
├── confusion_matrix.png
├── training_history.png
├── f1_scores.png
└── results.json
```

---

# 💡 Applications

- Smart Healthcare Systems
- Non-invasive Diagnostics
- Medical AI Research
- Biometric Healthcare Analysis
- Fast Blood Group Screening

---

# 🔮 Future Improvements

- Real-time fingerprint scanner integration
- Mobile application deployment
- Cloud hosting
- Explainable AI visualization
- Improved real-world accuracy
- Larger dataset training

---

# 📚 Research Reference

Based on:

> “Non-Invasive Technique for Fingerprint-Based Blood Group Identification”  
> ICAECT 2025 Research Paper

---

# 👨‍💻 Author

## Vinay Avula

B.Tech Final Year Major Project  
Department of Computer Science Engineering

---

# 🏷️ Suggested GitHub Topics

```text
deep-learning
tensorflow
cnn
computer-vision
flask
machine-learning
python
mobilenetv2
healthcare-ai
artificial-intelligence
```

---

# 📜 License

This project is developed for educational and research purposes only.

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository  
🍴 Fork the project  
📢 Share with others  

---