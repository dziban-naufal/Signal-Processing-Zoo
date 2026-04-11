# signal-processing-zoo
This git is dedicated for cloud storage and also showcase on my work on several signal processing techniques, not exclusively about signal processing system engineering, also encompass about pattern recognition, blind source separation, transformation, and more

# ECG Signal Analysis using Wavelet Transform

## 📌 Overview
This project analyzes ECG signals using wavelet decomposition to extract features for classification.

## ⚙️ Methods
- Preprocessing: Bandpass filter (0.5–150 Hz)
- Feature extraction: Wavelet transform
- Model: SVM classifier

## 📊 Results
Accuracy: 92%

## 📁 Structure
- `src/`: main code
- `results/`: output plots

## ▶️ How to Run
```bash
pip install -r requirements.txt
python src/main.py
