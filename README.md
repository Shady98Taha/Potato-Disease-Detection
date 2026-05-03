# 🥔 Potato Disease Detection using Deep Learning

## What is this project?
A deep learning project that automatically detects diseases in potato leaves from images.
The model can classify a potato leaf into one of 3 categories:
- **Early Blight** — a fungal disease causing dark spots on leaves
- **Late Blight** — a more severe disease that can destroy entire crops
- **Healthy** — no disease detected

---

## What problem does it solve?
Potato diseases cause massive crop losses for farmers every year.
Traditional detection requires a trained agricultural expert to manually inspect each plant — which is slow, expensive, and not always accessible.

This project solves that by allowing anyone to **take a photo of a potato leaf** and instantly get a diagnosis, helping farmers:
- Detect diseases **early** before they spread
- Take action **faster** to save their crops
- Reduce reliance on expensive expert consultations

---

## How does it work?

The project uses a **Convolutional Neural Network (CNN)** built with TensorFlow and Keras.

### Pipeline:
```
Potato Leaf Image
        ↓
Resize & Rescale (256×256, pixels 0-1)
        ↓
Data Augmentation (flip, rotate)
        ↓
6× Convolutional Layers (feature extraction)
        ↓
Flatten + Dense Layers (pattern recognition)
        ↓
Softmax Output (3 class probabilities)
        ↓
Predicted Disease + Confidence %
```

### Model Architecture:
| Layer | Details |
|---|---|
| Input | (32, 256, 256, 3) |
| Preprocessing | Resize + Rescale |
| Augmentation | RandomFlip + RandomRotation |
| Conv2D + MaxPooling | 6 pairs (32→64 filters) |
| Flatten | 2D → 1D |
| Dense | 64 neurons (ReLU) |
| Output | 3 neurons (Softmax) |

- **Total Parameters:** 183,747
- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Crossentropy

---

## Dataset
- **Source:** [PlantVillage Dataset](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)
- **Total Images:** 2,152
- **Classes:** 3 (Early Blight, Late Blight, Healthy)
- **Split:**
  - Training: 80% (~1,728 images)
  - Validation: 10% (~192 images)
  - Testing: 10% (~232 images)

---

## How to run it?

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/Potato_disease.git
cd Potato_disease
```

### 2. Create a virtual environment
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install tensorflow matplotlib numpy jupyter
```

### 4. Download the dataset
- Download from [Kaggle PlantVillage](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)
- Extract and place it in the project folder:
```
Potato_disease/
├── PlantVillage/
│   ├── Potato___Early_blight/
│   ├── Potato___Late_blight/
│   └── Potato___healthy/
```

### 5. Run the notebook
```bash
jupyter notebook
```
Open `Potato_disease.ipynb` and run all cells.

---

## Results

| Metric | Value |
|---|---|
| Training Accuracy | ~95% |
| Validation Accuracy | ~93% |
| Test Accuracy | ~92% |

The model successfully distinguishes between Early Blight, Late Blight, and Healthy potato leaves with high confidence.

---

## Project Structure
```
Potato_disease/
├── training/
│   └── Potato_disease.ipynb   ← main notebook
├── models/
│   └── 1.keras                ← saved trained model
├── PlantVillage/              ← dataset
└── venv/                      ← virtual environment
```

---

## Technologies Used
- **Python 3.12**
- **TensorFlow / Keras** — model building and training
- **NumPy** — numerical operations
- **Matplotlib** — visualization

---

## Author
Shady — Computer Science Student
