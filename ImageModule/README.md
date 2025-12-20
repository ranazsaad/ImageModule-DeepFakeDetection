# Real vs Fake Image Detection using Metaheuristic Optimization



## 1. Introduction
Detecting real versus fake (deepfake) images is a critical challenge today. This project enhances a deep learning model using **metaheuristic optimization** for hyperparameter tuning and **Explainable AI (XAI)** techniques to improve both accuracy and trustworthiness.

---

## 2. Dataset
- **Source:** Real & Fake Images Dataset for Image Forensics (Kaggle)  
- **Size:** ~2.95 GB  
- **Images:** ~7,000  
- **Structure:** Train / Validation / Test → Real & Fake folders  


## 3. Base Model
- **Architecture:** Vision Transformer (ViT)
- **Model:** `vit-base-patch16-224-in21k` (pretrained)
- **Enhancements:**  
  - CNN block on patch embeddings  
  - Fully connected layers for binary classification  
- **Training:** CrossEntropyLoss + Adam optimizer

---

## 4. Metaheuristic Optimization Results

### Hyperparameter Tuning
| Algorithm | Accuracy |
|---------|----------|
| Hill Climbing | 95.22% |
| Simulated Annealing (SA) | 96.05% |
| PSO | 56.93% |
| Wolf + SA | 96.05% |
| **Firefly + SA** | **97.0%** |
| Bat Algorithm | 94.91% |
| ACO (Feature Selection) | 95.93% |

 Firefly Optimization combined with SA achieved the best performance.

---

## 5. Explainable AI (XAI) Optimization
XAI techniques were applied to the **best model (Firefly + SA)** to improve interpretability.

### Optimized XAI Methods
- **Grad-CAM × PSO:** Sharper and more focused heatmaps  
- **Grad-CAM × Cuckoo Search:** Improved stability and contrast  
- **LIME × Artificial Bee Colony:** Higher explanation fidelity  
- **SHAP × Whale Optimization:** More reliable feature attribution  

---

## 6. Summary
- Metaheuristics significantly boosted detection accuracy.
- Firefly + SA achieved the **highest accuracy (97%)**.
- Not all optimizers performed equally well (e.g. PSO).
- XAI optimization improved explanation clarity and trust.

---

## Conclusion
This project demonstrates that combining **Vision Transformers**, **metaheuristic optimization**, and **explainable AI** leads to a more accurate, interpretable, and reliable deepfake detection system. The final outcome is a **single, fully optimized, and explainable model** for real vs fake image classification.
