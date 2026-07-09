 Plant Disease Detection using Deep Learning 

 Overview

This project presents an AI-based plant disease detection system that uses deep learning and computer vision to classify plant diseases from leaf images. The model is designed to assist in early disease identification, which can support precision agriculture and improve crop management.

The system uses **EfficientNetB0 transfer learning** with fine-tuning to recognize different plant health conditions from the PlantVillage dataset. The complete pipeline includes data preprocessing, augmentation, model training, fine-tuning, and evaluation.

 Model Architecture

- **Deep Learning Framework:** TensorFlow / Keras
- **Architecture:** EfficientNetB0
- **Learning Approach:** Transfer Learning + Fine-tuning
- **Input Image Size:** 224 × 224 pixels
- **Classification Type:** Multi-class image classification

 Dataset

The model was trained using the **PlantVillage dataset**, containing images of healthy and diseased plant leaves.

The project classifies 12 different classes, including:

- Pepper bacterial spot
- Pepper healthy
- Potato early blight
- Potato late blight
- Potato healthy
- Tomato bacterial spot
- Tomato early blight
- Tomato late blight
- Tomato Septoria leaf spot
- Tomato Yellow Leaf Curl Virus
- Tomato mosaic virus
- Tomato healthy

Methodology

The workflow consists of:

1. Data collection and preparation
2. Image resizing and preprocessing
3. Data augmentation to improve generalization
4. Transfer learning using pretrained EfficientNetB0
5. Fine-tuning selected layers
6. Model evaluation using accuracy, precision, recall, F1-score, and confusion matrix

 Results

The fine-tuned model achieved:

- Validation Accuracy: ~99.5%
- Strong performance across all 12 disease classes
- High precision and recall demonstrated through classification metrics

 Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Scikit-learn
- OpenCV
- Matplotlib
- Google Colab (GPU training)

 How to Run

Clone this repository:

```bash
git clone https://github.com/yourusername/plant-disease-detection-ai.git