# 🫁 Chest X-ray Image Classification with CNN

This project focuses on medical image classification using **Convolutional Neural Networks (CNNs)** applied to chest X-ray images.

The task is formulated as an **image classification problem** with a strong emphasis on:
- data quality analysis,
- model robustness,
- and clinically meaningful evaluation.

Both **TensorFlow** and **PyTorch** frameworks are used to explore different deep learning approaches.

---

## 🎯 Project Goal

The main goal of this project is to build and evaluate CNN-based models for chest X-ray classification while demonstrating a complete deep learning workflow:

- data-centric exploratory analysis,
- baseline CNN modeling,
- transfer learning with pre-trained architectures,
- hyperparameter optimization,
- and model performance analysis.

Special attention is given to **medical constraints**, where false predictions may have significant real-world impact.

---

## 📊 Dataset

- Domain: **Medical imaging**
- Data type: Chest X-ray images
- Task: **Image classification**
- Classes: Binary or multiclass (depending on dataset configuration)

The dataset follows a typical folder-based image structure and represents a realistic medical imaging scenario.

---

## 🧪 Project Structure
```
CNN_X-Ray_classification
├── notebooks/
│ └── CNN_X-Ray_classification.ipynb
├── README.md
└── requirements.txt
```

---

## 🔍 Data-Centric EDA

Before training any model, the dataset is analyzed to understand:

- class balance,
- sample image distributions,
- image resolution and quality,
- potential corrupted or duplicated files.

This step ensures that modeling decisions are driven by data characteristics rather than assumptions.

---

## 🧠 Modeling Approach

The following approaches are explored:

### 1️⃣ Baseline CNN
- Custom convolutional layers
- Pooling and regularization
- Early stopping to prevent overfitting

### 2️⃣ Transfer Learning
- Pre-trained **ResNet** architecture
- Frozen backbone with fine-tuning
- Image preprocessing using model-specific normalization

### 3️⃣ Hyperparameter Optimization
- **Optuna** is used to explore learning rates, regularization strength, and architecture parameters
- Objective-driven optimization based on validation performance

Both **TensorFlow/Keras** and **PyTorch** implementations are included to demonstrate framework flexibility.

---

## 📊 Evaluation Metrics

Model performance is evaluated using metrics suitable for medical image classification:

- Accuracy
- Precision / Recall
- F1-score
- Confusion Matrix
- ROC-AUC (when applicable)

Error analysis is performed to better understand misclassified cases.

---

## 🛠️ Tools & Libraries

- Python
- numpy, pandas
- matplotlib, seaborn
- scikit-learn
- OpenCV
- TensorFlow / Keras
- PyTorch, TorchVision
- Optuna
- torchxrayvision

All dependencies are listed in `requirements.txt`.

---

## ⚠️ Important Note

This project prioritizes **interpretation and validation of model behavior** over aggressive performance tuning.
In medical applications, understanding model limitations is as important as achieving high accuracy.

---

## 📌 Status

🚧 Work in progress  
The project may be extended with additional architectures, explainability techniques (e.g. Grad-CAM), or robustness analysis.