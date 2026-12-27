# 🌿 Silkreto Model Training

Hello, Good Day! 👋  

This repository contains the documentation for the **Silkreto Model Training**, including the training procedures, generated results, and other related materials used throughout the experimentation process.

The purpose of this repository is to keep a clear record of the model training workflow, dataset usage, and experimental outputs for reference and future improvements.

---

## Python Environment Setup

Install the notebook dependencies once from the repository root:

```bash
python -m pip install -r requirements.txt
```

The requirements file includes PyTorch, Ultralytics, Matplotlib, and pandas. It also configures the PyTorch CUDA 13.0 package index used by the training notebooks. In Jupyter, select the Python environment where these packages were installed. Imports remain in each notebook so it is clear which libraries that notebook uses.

---

## 📌 Important Note

During the course of the research, a revision was made to the dataset labeling. Originally, the label **"Diseased (`D`)"** was used. However, it was later updated to **"Unhealthy (`UH`)"** to better represent the classification used in the study. Because of this change, some of the generated results found in this repository may still contain the initial label format **(`D`)**, since those results were produced before the label revision was implemented.

---

## ⚠️ Retraining Notice

Due to time constraints, the researchers were unable to conduct retraining of the model using the updated label **(`UH`)**. As a result, some outputs and recorded experiments still correspond to the initial training configuration. Future updates may include retraining the model using the revised labeling scheme for improved consistency.

---

## 📂 Repository Contents

This repository includes:

- 📊 Training results and experiments  
- 🧪 Augmentation testing results  
- 🧠 Raw training notebooks  
- 🎨 Color prediction outputs  
- 🐛 Silkworm Raw and Augmented Dataset *(available upon request)*  

---

## 📬 Dataset Access & Concerns

The **Silkworm Raw and Augmented Dataset** used in this project is **not publicly included in this repository**.

If you have concerns, questions, or would like to request access to the dataset for **research or academic purposes**, you may contact the researcher via email.

📧 **Email:** jlegaspina8683@student.dmmmsu.edu.ph

Please include a brief description of your request and intended use of the dataset when sending an email.