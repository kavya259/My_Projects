# Genomic Data Classification with Custom PyTorch Data Loader & 1D CNN Models

## Overview
This project extends **Project-1** by creating a **custom PyTorch data loader** for one-hot encoded genomic sequences and training **1D CNN-based models** (AlexNet and Network in Network) to classify DNA accessibility.

The dataset contains genomic sequences labeled as:
- **1** → DNA Accessible
- **0** → DNA Not-Accessible

The workflow covers:
- Data preprocessing & labeling
- One-hot encoding
- Custom dataset & data loader creation
- Model training & evaluation with AlexNet and NiN
- Comparative analysis using accuracy plots and confusion matrices

---

##  Features
- **Data Labeling** → Assigns binary labels to sequences.
- **Data Combination** → Merges multiple files into a single labeled dataset.
- **One-Hot Encoding** → Converts DNA sequences into 4-channel numerical arrays (A, T, G, C).
- **Tensor Conversion** → Transforms encoded data into PyTorch tensors.
- **Custom PyTorch Dataset** → Efficient handling of genomic data for training/testing.
- **Train/Test Split** → 80% training, 20% testing.
- **Model Training**:
  - AlexNet (1D CNN adaptation)
  - NiN (1D CNN adaptation)
  - Two hyperparameter settings per model.
- **Experiments**:
  - 4 total runs (AlexNet ×2, NiN ×2)
  - Minimum 10,000 data points per run.
- **Evaluation**:
  - Accuracy vs Epoch plots (all runs combined).
  - Confusion matrices for each experiment.

---

## 🛠 Tech Stack
- **Language**: Python 3.x
- **Libraries**: PyTorch, NumPy, Matplotlib, Scikit-learn
- **Models**: AlexNet (1D CNN), Network in Network (1D CNN)

---


---

## 📊 Workflow
1. **Data Preparation**
   - Merge and label DNA sequence files.
   - Optionally create smaller subsets for quick testing.
2. **Encoding**
   - One-hot encode sequences → NumPy arrays → PyTorch tensors.
3. **Custom Dataset & Data Loader**
   - Implemented with `torch.utils.data.Dataset` for efficient loading.
4. **Model Training**
   - Train AlexNet & NiN for 5 epochs each with two hyperparameter sets.
5. **Evaluation**
   - Plot accuracy curves and generate confusion matrices.

---

## 📈 Results
- **Accuracy vs Epoch Plot** → Compares all 4 experimental runs in a single graph.
- **Confusion Matrices** → Shows model classification performance for each hyperparameter setting.

---

## 📦 Installation
```bash
# Clone repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install -r requirements.txt


Usage:
# Step 1: Preprocess and encode data
python preprocess.py

# Step 2: Train models
python train.py

# Step 3: Generate plots and confusion matrices
python evaluate.py


👩‍💻 Author
Kavya Saraboju
MS in Computer Science | SIUE
