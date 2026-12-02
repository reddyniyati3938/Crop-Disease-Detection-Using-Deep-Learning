# 🌿 Crop Disease Detection Using Deep Learning

## 📌 About the Project
This project uses a Convolutional Neural Network (CNN) to identify and classify diseases in tomato leaves using leaf images. It aims to support early disease identification and help reduce crop losses.

## 🎯 Objectives
- Detect diseases in tomato leaves.
- Classify images into five categories.
- Build a CNN-based deep learning model.
- Evaluate model performance using standard metrics.

## 📊 Dataset
- Dataset: PlantVillage
- Crop: Tomato
- Total images: 7,579
- Image dimensions: 224 × 224 pixels
- Number of classes: 5

### Classes
1. Healthy
2. Early Blight
3. Late Blight
4. Leaf Mold
5. Bacterial Spot

## 🛠️ Technologies Used
- Python
- TensorFlow and Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## 🧠 CNN Model Architecture
Input Image → Rescaling → Conv2D (16) → MaxPooling → Conv2D (32) → MaxPooling → Conv2D (64) → MaxPooling → Global Average Pooling → Dense (64) → Dropout (0.3) → Softmax (5 classes)

## ⚙️ Training Configuration
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Epochs: 10
- Batch Size: 32
- Image Size: 224 × 224

## 📈 Model Performance

| Metric | Result |
|---|---:|
| Best Validation Accuracy | 81.52% |
| Test Accuracy | 78.99% |
| Weighted Precision | 0.80 |
| Weighted Recall | 0.81 |
| Weighted F1-Score | 0.80 |

## 📷 Results

### Training and Validation Accuracy
![Training Accuracy](training_validation_accuracy.png)

### Training and Validation Loss
![Training Loss](training_validation_loss.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

## 🚀 Future Enhancements
- Improve accuracy using transfer learning.
- Add more crop and disease categories.
- Develop a web or mobile application.
- Support real-time disease detection.

## 👩‍💻 Project Information
**Project:** Crop Disease Detection Using Deep Learning

**Institution:** Vellore Institute of Technology, Bhopal

**Project Team:** Add all three team members' names here.

## 📚 References
- PlantVillage Dataset
- TensorFlow and Keras Documentation
- Research literature on plant disease classification

---
*Developed as an academic deep learning project.*
