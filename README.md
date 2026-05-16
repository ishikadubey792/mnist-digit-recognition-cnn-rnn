# Handwritten Digit Classification using CNN & RNN

## Project Overview

This project focuses on handwritten digit recognition using Deep Learning techniques. Two different neural network architectures — Convolutional Neural Network (CNN) and Recurrent Neural Network (RNN) — were implemented and compared using the MNIST dataset.

The system is capable of classifying handwritten digits from 0–9 with high accuracy.

---

## Features

- Handwritten digit classification
- CNN model implementation
- RNN model implementation
- Model comparison (CNN vs RNN)
- Accuracy and loss visualization
- Confusion matrix analysis
- Trained model saving using `.h5`
- Future scope for React + Flask UI integration

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- VS Code

---

## Dataset

The project uses the **MNIST Handwritten Digit Dataset**.

Dataset Details:
- 70,000 grayscale images
- Image size: 28×28 pixels
- Digits: 0–9

---

## CNN Architecture

Input Layer  
→ Conv2D  
→ MaxPooling  
→ Conv2D  
→ MaxPooling  
→ Flatten  
→ Dense  
→ Dropout  
→ Output Layer

---

## RNN Architecture

Input Layer  
→ SimpleRNN  
→ Dense  
→ Dropout  
→ Output Layer

---

## Model Performance

| Model | Accuracy |
|-------|-----------|
| CNN | ~98–99% |
| RNN | ~94–97% |

CNN performed better because it is specifically designed for image-based feature extraction.

---

## Project Structure

```bash
DIGIT_CLASSIFICATION/

├── backend/
├── frontend/
├── models/
│   ├── cnn_model.h5
│   └── rnn_model.h5
│
├── notebooks/
│   └── MNIST_Digit_Classification.ipynb
│
├── screenshots/
│
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone <your-repository-link>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook or backend server.

---

## Trained Models

The trained deep learning models are stored inside the `models/` directory.

- `cnn_model.h5`
- `rnn_model.h5`

---

## Future Improvements

- Interactive React UI
- Flask backend integration
- Real-time digit prediction
- Draw & Write modes
- CNN vs RNN live comparison
- Deployment using Render/Netlify

---

## Screenshots

Project screenshots will be added here.

---

## Author

Ishika Dubey

MSc Data Science & Machine Learning Student