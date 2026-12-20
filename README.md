# Skin Lesion Classification

A deep learning-based skin lesion classification system built on the **HAM10000** dataset (10,015 dermoscopic images) and extended with normal skin imagery (dry and oily skin types) to support automated identification of malignant, benign, and healthy skin categories.

**Tech Stack:** Python · TensorFlow · Keras · CNNs · Transfer Learning · Computer Vision · Scikit-learn

---

## Highlight Results

| Experiment / Model                  | Dataset & Scope                                | Input Resolution      | Accuracy        | Key Takeaway                                                                                                                     |
| ----------------------------------- | ---------------------------------------------- | --------------------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **CompactGlobalNet** (Custom CNN)   | HAM10000 (7 diagnostic classes)                | `28×28`               | **98.1%**       | Custom CNN architecture designed for high generalization on dermoscopic lesion classification                                    |
| **8-Class Extended Classifier**     | HAM10000 + Normal Skin (dry & oily skin types) | `28×28`               | **97.26%**      | Successfully scales classification from 7 lesion categories to 8 classes including normal skin                                   |
| **Resolution Generalization Study** | `28×28` vs. `224×224` comparison               | `28×28` vs. `224×224` | **~17% higher** | Experimentally validated that low-resolution `28×28` inputs significantly improved generalization over standard `224×224` images |

### Key Achievements

- **7-Class Dermoscopic Classification (HAM10000):** Trained and evaluated deep learning models on 10,015 dermoscopic images across 7 diagnostic categories—supporting the identification of malignant and benign lesions:
  - Actinic Keratoses (`akiec`)
  - Basal Cell Carcinoma (`bcc`)
  - Benign Keratosis (`bkl`)
  - Dermatofibroma (`df`)
  - Melanoma (`mel`)
  - Melanocytic Nevus (`nv`)
  - Vascular Lesion (`vasc`)
- **Custom Architecture (`CompactGlobalNet`):** Designed and implemented a lightweight custom CNN in TensorFlow/Keras that achieved **98.1%** classification accuracy on HAM10000.
- **8-Class Extension with Normal Skin:** Integrated an additional dataset of normal skin images (dry and oily skin types) with HAM10000, extending the pipeline to 8 classes while maintaining **97.26%** accuracy.
- **Low-Resolution Generalization Discovery:** Discovered and experimentally validated that `28×28` low-resolution inputs substantially improved model generalization, outperforming standard `224×224` image pipelines by approximately **17%**.

---

## Repository Structure

```text
├── Data-download/          # Dataset download notebooks (HAM10000)
├── preprocessing/          # Image preprocessing and balancing notebooks
├── model-inference_V1/     # Custom CNNs (28×28, 7-class & 8-class dry/oily), Dual-CNN & Xception experiments
├── model-inference_V2/     # Vision Transformer (ViT) inference experiments
├── Explainable-AI/         # XAI / Grad-CAM exploration
├── prediction/             # Inference pipeline notebooks
└── requirements.txt        # Project dependencies
```

---

## High-Level Pipeline

```text
CSV with Image URLs/Paths
        ↓
Image Download
        ↓
Preprocessing (Resizing: 28×28 / 224×224, Augmenting, Class Balancing)
        ↓
Model Inference (CompactGlobalNet / Transfer Learning CNNs / ViT)
        ↓
Prediction + Confidence Score
        ↓
Grad-CAM Heatmap + Natural Language Explanation
        ↓
CSV Output + Explanation Folder
```

---

## 1. Preprocessing Strategy

### Class Imbalance Handling

- **Oversampling** minority classes (e.g., `RandomOverSampler` / `WeightedRandomSampler`)
- **Weighted CrossEntropyLoss** or **Focal Loss**
- **Data Augmentation** (especially for melanoma & minority classes):
  - Random Rotation (0–360°)
  - Flip (horizontal & vertical)
  - Brightness/Contrast Shift
  - Zoom & Crop

### Image Preprocessing

- **Low-Resolution Custom CNN Pipeline:** Resize to `28×28` RGB (experimentally shown to improve generalization by ~17% over `224×224`)
- **Transfer Learning / ViT Pipeline:** Resize to `224×224` (CNNs) or `256×256` (ViT) and normalize using ImageNet statistics

---

## 2. Model Selection & Training

### Approach 1: Custom CNN (`CompactGlobalNet`)

- Custom convolutional neural network built with TensorFlow / Keras targeting `28×28×3` inputs
- Achieves **98.1%** accuracy on the 7-class HAM10000 benchmark and **97.26%** on the 8-class (HAM10000 + dry/oily normal skin) extension

### Approach 2: Transfer Learning & Dual-CNN

- Models explored: **Xception**, **Dual-CNN**, **EfficientNet-B0**, **ResNet-50**, **DenseNet-121**
- Transfer learning pretrained on ImageNet with fine-tuned top layers and classifier heads

### Approach 3: Vision Transformers (ViT)

- HuggingFace `ViTForImageClassification` (`google/vit-base-patch16-224-in21k`) / `timm`
- Requires careful regularization and augmentation due to dataset size sensitivity

---

## 3. Inference Output

- Predicted Class (e.g., Melanoma, Nevus, Normal Skin)
- Confidence Score (softmax output)
- Image Name
- Store in a CSV:

  ```csv
  image_name, predicted_class, confidence, explanation_image_path, explanation_text
  ```

---

## 4. Explainable AI (XAI)

### Grad-CAM / SmoothGradCAM++

- For CNNs (CompactGlobalNet, EfficientNet, ResNet, DenseNet)
- Overlay heatmap over input image
- Save explanation images for review

### LIME & SHAP (Optional for advanced explainability)

- LIME: Model-agnostic superpixel importance
- SHAP: For models that also use structured metadata (age, anatomical location)

### Quantitative XAI (optional if lesion masks are available)

- IoU (Grad-CAM vs. lesion mask)
- Pointing Game Metric

---

## 5. NLP Explanation Generator

- **Template-Based NLG** (simple & fast):

  > “The model predicts melanoma with 92% confidence. The region of focus shows dark pigmentation and irregular shape.”

- **LLM-Based NLG** (dynamic, flexible):
  - Prompt an LLM with the predicted class, confidence score, extracted visual features, and Grad-CAM heatmap summary.

---

## 6. Evaluation Metrics

- Overall & Per-class **Accuracy**, **Precision**, **Recall**, **F1-score**
- **Confusion Matrix**
- **ROC-AUC** for each class
- **Grad-CAM reviews** (qualitative / clinical analysis)

---

## 7. Setup

```bash
pip install -r requirements.txt
```

---

## 8. Roadmap & Pipeline Checklist

| Step | Task                                                       |
| ---- | ---------------------------------------------------------- |
| 1    | Collect & organize HAM10000 + normal skin dataset          |
| 2    | Implement preprocessing, resizing (`28×28`), & balancing   |
| 3    | Build & train custom CNN (`CompactGlobalNet`)              |
| 4    | Evaluate 7-class (98.1%) & 8-class (97.26%) performance    |
| 5    | Benchmark `28×28` vs. `224×224` & transfer-learning models |
| 6    | Integrate Grad-CAM explanations & NLP explanation output   |
| 7    | Export structured predictions & visual explanations        |
