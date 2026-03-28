# 🎙️ Spoken Language Identification (LID) System

A deep learning-based system to automatically identify the spoken language from audio signals using MFCC feature extraction and a CNN model.

---

## 🚀 Overview

This project focuses on building an end-to-end **Spoken Language Identification (LID)** system. It processes raw audio signals, extracts meaningful features, and classifies them into different languages using a Convolutional Neural Network (CNN).

---

## 🧠 Key Features

- 🔊 Audio preprocessing and normalization
- 🎯 MFCC (Mel-Frequency Cepstral Coefficients) feature extraction
- 🧮 Custom signal processing pipeline:
  - Pre-emphasis
  - Framing & Windowing
  - Fast Fourier Transform (FFT)
  - Mel Filter Banks
- 🤖 CNN-based deep learning model for classification
- 📈 Achieved **98%+ accuracy**
- ⚙️ Model optimization using:
  - Learning rate scheduling
  - Model checkpoints

---

## 🛠️ Tech Stack

- **Programming Language:** Python  
- **Libraries & Frameworks:**  
  - TensorFlow / Keras  
  - NumPy  
  - Pandas  
  - Librosa  
  - Matplotlib  

---


---

## ⚙️ How It Works

1. **Audio Input**
   - Raw speech signals are loaded and normalized.

2. **Feature Extraction**
   - MFCC features are extracted using:
     - Pre-emphasis filtering
     - Framing & windowing
     - FFT
     - Mel filter banks

3. **Model Training**
   - CNN model is trained on extracted MFCC features.

4. **Prediction**
   - Model predicts the spoken language from new audio samples.

---

## 📊 Results

- ✅ Achieved **98%+ classification accuracy**
- 📉 Reduced overfitting using checkpointing and tuning
- ⚡ Efficient feature extraction pipeline

---

