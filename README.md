

---

# 🧠 Skin Lesion Classification using Deep Learning

**Comparative Study on HAM10000 Dataset**

Automated skin lesion classification using deep learning to support **early melanoma detection**.
This project presents a **rigorous comparative analysis of CNN architectures** and uncovers a **counterintuitive but impactful insight**: **aggressive image downsampling dramatically improves generalization** on the HAM10000 dataset.

---

## 📌 Highlights

* ✅ **98.1% test accuracy** with a compact Custom CNN
* 📉 **28×28 images outperform 224×224 by ~17% accuracy**
* 🧪 Statistically validated results (McNemar’s Test, Bootstrap CIs)
* 🔍 Grad-CAM–based interpretability
* ⚖️ Class-imbalance–aware training
* 🏥 Focused on real-world medical imaging challenges

---

## 📖 Overview

Skin cancer—especially **malignant melanoma**—poses a major public health challenge where **early detection is critical**. Traditional diagnosis relies on expert visual inspection, which is:

* Time-intensive
* Subjective
* Prone to inter-observer variability

This project explores **deep learning–based diagnostic assistance** using dermatoscopic images and investigates how **model architecture and input resolution** affect performance.

---

## 🗂 Dataset

**HAM10000 (Human Against Machine with 10,000 Images)**

* **10,015 dermatoscopic images**
* **7 diagnostic classes**:

  * `akiec`, `bcc`, `bkl`, `df`, `mel`, `nv`, `vasc`
* Highly **imbalanced** (NV dominates)
* Multi-source → device & acquisition artifacts present

---

## 🧠 Models Evaluated

### 🔹 Transfer Learning Models

* **Xception**
* **MobileNet**
* **ResNet-50**
* **EfficientNet (B0–B3)**

### 🔹 Custom Architectures

* **Custom CNN (1.2M params)** ✅ *Best performing*
* **Dual CNN**
* **Double CNN**

### 🔹 Ensembles

* Xception + EfficientNet
* Xception + ResNet + MobileNet

---

## 🧪 Key Experiment: Resolution Investigation

A controlled experiment was conducted using **the same Custom CNN** trained at different input resolutions:

| Resolution | Accuracy (%) |
| ---------- | ------------ |
| 224×224    | 81.2         |
| 128×128    | 84.9         |
| 64×64      | 89.3         |
| 48×48      | 92.7         |
| **28×28**  | **98.1** ⭐   |

### 🔍 Insight

Aggressive downsampling:

* Removes high-frequency noise (hair, glare, rulers)
* Acts as a **strong implicit regularizer**
* Forces the model to learn **global lesion structure**
* Improves generalization on heterogeneous datasets

---

## 🧪 Experimental Setup

* **Train / Val / Test Split**: 80 / 10 / 10
* **Optimizer**: Adam / AdamW
* **Loss**: Categorical Crossentropy
* **Regularization**: EarlyStopping, ReduceLROnPlateau
* **Imbalance Handling**: Class-weighted loss
* **Epochs**: 25–50

---

## 📊 Evaluation Metrics

* Accuracy
* Precision, Recall, Macro F1-score
* ROC-AUC (per class & macro)
* Confusion Matrix
* **Grad-CAM visual explanations**
* **McNemar’s Test** for statistical significance

---

## 🏆 Results Summary

* **Custom CNN achieved 98.1% accuracy and 0.98 Macro F1**
* Outperformed deeper transfer-learning models on low-resolution inputs
* Ensembles improved stability but showed diminishing returns
* Demonstrated that **model capacity must match input complexity**

---

## ⚠️ Important Note (Clinical Context)

While results are strong, **28×28 performance may reflect dataset-specific biases**.
Clinical deployment requires:

* External validation
* Prospective testing
* Explainability & fairness audits

This project focuses on **research insight and engineering rigor**, not medical diagnosis claims.

---

## 🛠 Tech Stack

* **Python**
* **TensorFlow / Keras**
* **NumPy, Pandas**
* **Matplotlib, Seaborn**
* **Grad-CAM**
* **Scikit-learn**

---

## 🎯 What This Project Demonstrates

* Deep understanding of **CNNs & transfer learning**
* Ability to **question assumptions** (resolution ≠ always better)
* Strong **experimental design & statistical reasoning**
* Applied ML thinking for **real-world, noisy datasets**
* Research-quality documentation & validation

---

## 👨‍💻 Authors

* **Sandesh Tirupathi Lavshetty**
* Om Patil
* Shubham Kumar Das
* Chaitanya Danai
* Santosh Kumar Shau

**Department of Computer Science & AI**
Indian Institute of Information Technology, Nagpur

---

## 📄 License

This project is released under the **MIT License**.

---


