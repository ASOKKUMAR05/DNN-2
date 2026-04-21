# 🌿 Plant Disease Detection using Deep Neural Network (DNN)

A deep learning project for detecting plant diseases from leaf images using a Deep Neural Network (DNN), trained on the **PlantVillage dataset**.

---

## 📌 Project Overview

This project classifies plant leaf images into **16 disease categories** across multiple crops including:

- 🌶️ Pepper — Bacterial Spot, Healthy
- 🥔 Potato — Early Blight, Late Blight, Healthy
- 🍅 Tomato — Bacterial Spot, Early Blight, Late Blight, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Yellow Leaf Curl Virus, Mosaic Virus, Healthy

---

## 📁 Project Structure

```
plantdisease/
├── train.py          # Model training script
├── evaluate.py       # Model evaluation script
├── table.txt         # Results table
├── used.txt          # Notes / references
└── README.md
```

---

## 🗃️ Dataset

**PlantVillage Dataset** — 16 classes of plant diseases.

> ⚠️ The dataset is **not included** in this repository due to size constraints.  
> Download it from [Kaggle – PlantVillage Dataset](https://www.kaggle.com/datasets/emmarex/plantdisease).

---

## 🚀 How to Run

### 1. Install Dependencies
```bash
pip install tensorflow numpy matplotlib scikit-learn opencv-python
```

### 2. Train the Model
```bash
python train.py
```

### 3. Evaluate the Model
```bash
python evaluate.py
```

---

## 🧠 Model Architecture

- Deep Neural Network (DNN)
- Input: Leaf images (resized)
- Output: 16-class disease classification

---

## 📊 Results

See `table.txt` for accuracy and loss metrics.

---

## 👤 Author

**ASOKKUMAR05**  
GitHub: [https://github.com/ASOKKUMAR05](https://github.com/ASOKKUMAR05)
