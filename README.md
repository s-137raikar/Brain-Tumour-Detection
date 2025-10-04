# 🧠 FractureNet: CNN-Based Bone Fracture Detection using Deep Learning  

![Python](https://img.shields.io/badge/Python-3.10-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![Keras](https://img.shields.io/badge/Keras-DeepLearning-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## 🚀 Project Overview  
**FractureNet** is a **Convolutional Neural Network (CNN)** based machine learning project designed to detect **bone fractures** from X-ray images with high accuracy.  
This model leverages **deep learning architectures** to assist medical professionals in early fracture identification and diagnosis, thereby reducing diagnostic errors and accelerating patient care.

---

## 🎯 Objectives  
- Build an **AI-driven diagnostic model** for detecting bone fractures from X-ray scans.  
- Employ a **CNN architecture** for feature extraction and classification.  
- Enhance model accuracy using **data augmentation, regularization, and transfer learning** techniques.  
- Demonstrate real-world applicability of **Machine Learning in Healthcare**.

---

## 🧩 Tech Stack  

| Category | Tools & Technologies |
|-----------|----------------------|
| Language | Python 🐍 |
| Frameworks | TensorFlow, Keras |
| Visualization | Matplotlib, Seaborn |
| Data Handling | NumPy, Pandas |
| Environment | Jupyter Notebook |
| Dataset | Kaggle Bone Fracture Dataset |

---

## 🧠 Model Architecture  
- Input Layer: Preprocessed X-ray image (resized)  
- Convolutional Layers: For feature extraction  
- Pooling Layers: For dimensionality reduction  
- Dense Layers: For classification  
- Output Layer: Binary (Fracture / No Fracture)  

---

## 📊 Results & Evaluation  
- **Accuracy:** ~94% (on test data)  
- **Precision:** 92%  
- **Recall:** 93%  
- **F1 Score:** 92.5%  
- **Loss Function:** Binary Cross-Entropy  
- **Optimizer:** Adam  

The trained model successfully identifies bone fractures with high reliability across diverse datasets.

---

## 🧪 How to Run  

```bash
# Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git

# Navigate to the project directory
cd <your-repo-name>

# Install required dependencies
pip install -r requirements.txt

# Run the Jupyter Notebook
jupyter notebook "MlProjCNN.ipynb"
