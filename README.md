# FusionShield: URL-Based Phishing Detection using Reinforcement Learning

## 📌 Overview

FusionShield is a reinforcement learning-based phishing URL detection framework that combines **dual-stream feature fusion** (lexical + semantic) with a **Double Deep Q-Network (DDQN)** agent. The model is designed to operate solely on URL-based features without relying on external services such as DNS or WHOIS.

---

## 📂 Repository Structure

* **FusionShield.ipynb**
  Contains the complete implementation of the FusionShield model, including data preprocessing, feature fusion, model training, and evaluation.

* **LegitPhish_processed.csv**
  Preprocessed dataset containing phishing and benign URLs enriched with **29 extracted URL-based features**.

* **Synthetic_processed.csv**
  Synthetic adversarial dataset enriched with the same **29 URL-based features**, used for robustness evaluation.

* **PhiUSILL.csv**
  Raw dataset (not preprocessed). Used for cross-dataset generalization testing.

* **env.yaml**
  Environment configuration file containing all required dependencies for reproducibility.

---

## ⚙️ Requirements

* Python (recommended: 3.9 or higher)
* Conda (or Miniconda/Anaconda)
* GPU (optional but recommended for faster training)

---

## 🚀 Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd <repo-name>
```

### 2. Create the environment

```bash
conda env create -f env.yaml
conda activate <environment-name>
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the model

* Open **FusionShield.ipynb**
* Run all cells sequentially:

  * Data loading
  * Feature processing
  * Model training (DDQN)
  * Evaluation

---

## 🧠 Datasets Usage

* **LegitPhish_processed.csv** → Training + primary evaluation
* **Synthetic_processed.csv** → Adversarial robustness testing
* **PhiUSILL.csv** → Cross-dataset generalization (requires preprocessing)

---

## 🔁 Reproducibility

The model can be reproduced by:

1. Setting up the environment using `env.yaml`
2. Running `FusionShield.ipynb` end-to-end

---

## ⚠️ Notes

* Ensure correct file paths inside the notebook before execution.
* GPU acceleration is recommended for faster reinforcement learning training.
* The PhiUSILL dataset is intentionally kept raw without preprocessing due to file upload size limitations.


