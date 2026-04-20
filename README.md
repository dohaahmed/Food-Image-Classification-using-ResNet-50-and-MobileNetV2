# Food-Image-Classification-using-ResNet-50-and-MobileNetV2
Deep learning project for multi-class food image classification using transfer learning with ResNet-50 and MobileNetV2, including performance comparison and model optimization.

## Overview
This project presents a deep learning approach for multi-class food image classification, leveraging transfer learning techniques with state-of-the-art convolutional neural networks. The objective is to accurately classify food images into 35 distinct categories of Indian and Western appetizers, addressing challenges such as high intra-class similarity and visual complexity.

## Key Features
- Implementation of transfer learning using **ResNet-50** and **MobileNetV2**
- Comparative analysis of model performance, efficiency, and training time
- Data preprocessing and augmentation to improve generalization
- Fine-tuning strategy to enhance feature extraction and classification accuracy
- Use of regularization techniques such as dropout and early stopping

## Dataset
- Source: Kaggle Food Image Classification Dataset (https://www.kaggle.com/datasets/harishkumardatalab/food-image-classification-dataset)
- Size: ~24,000 images across 35 categories
- Preprocessing: Resized to 224x224 and normalized using model-specific functions

## Methodology
- Pre-trained CNN architectures adapted with custom classification layers
- Two-phase training strategy:
  - Feature extraction (frozen base model)
  - Fine-tuning (partial unfreezing with lower learning rate)
- Optimization using **Adam optimizer**
- Loss function: **Categorical Cross-Entropy**

## Results
- **ResNet-50** achieved higher classification accuracy due to deeper feature representation
- **MobileNetV2** demonstrated faster training and lower computational cost
- Data augmentation and fine-tuning significantly improved model performance

## Technologies Used
- Python
- TensorFlow / Keras
- Google Colab
- NumPy, Matplotlib

## Authors
- Doha Zaky  
- Jackson Swallow  
- Erik Herb  
- Grant Robison  

## Future Work
- Model deployment via web application or API
- Experimentation with advanced architectures (e.g., EfficientNet)
- Real-time food image classification system
