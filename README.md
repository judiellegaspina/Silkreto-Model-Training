# 🌿 Silkreto Model Training

Hello, Good Day! 👋  

This repository documents the **Silkreto Model Training** workflow. The notebooks preserve the outline and settings used for the original experiments and can serve as a reference for training and evaluating the models.

This is a documentation repository; it is not a public release of the research dataset or a complete archive of experiment outputs.

---

## Python Environment Setup

Install the notebook dependencies once from the repository root:

```bash
python -m pip install -r requirements.txt
```

The requirements file includes PyTorch, Ultralytics, Matplotlib, and pandas. It also configures the PyTorch CUDA 13.0 package index used by the training notebooks. In Jupyter, select the Python environment where these packages were installed. Imports remain in each notebook so it is clear which libraries that notebook uses.

---

## 📓 Notebooks and Experiment Artifacts

The notebooks document the main stages of the workflow, including raw and augmented training, evaluation, prediction, loss review, and TensorFlow Lite export. They record the approach and experiment settings; they do not mean that the generated run folders, evaluation outputs, plots, or predictions are included in this repository. Some evaluation and analysis notebooks depend on weights or CSV files produced by earlier training runs.

To run the notebooks and train or evaluate the models, you will need the dataset and any referenced experiment files. The dataset is intentionally not published here.

## 🏷️ Labeling Note

The label originally called **"Diseased (`D`)"** was later revised to **"Unhealthy (`UH`)"**. The notebooks document the original project workflow, so experiment references may reflect the earlier labeling and training configuration.

---

## 📂 Repository Contents

This repository includes:

- 📓 Notebooks documenting training, evaluation, prediction, and export workflows
- ⚙️ Shared Python dependency list
- 🧠 Model weight files present in the repository

Generated experiment results and the dataset are not included.

---

## 📬 Requesting Dataset Access

The **Silkworm Raw and Augmented Dataset** is intentionally kept private and is not included in this repository. If you would like to run the documented experiments, please request access from the researcher first. Access is for research or academic purposes and is subject to the researcher's approval.

When requesting access, include a short description of your research or academic purpose:

📧 **Email:** jlegaspina8683@student.dmmmsu.edu.ph
