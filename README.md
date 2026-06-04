
# Brain Tumor Classification using ResNet18

## Project Overview
This project uses a fine-tuned ResNet18 Convolutional Neural Network (CNN) to classify brain MRI scans into four diagnostic categories. The model specifically implements **Focal Loss** to handle class imbalances and improve the detection of difficult, diffuse tumors (such as Gliomas) that standard loss functions often miss.

## Dataset
The model was trained on the [Brain Tumor Classification MRI dataset from Kaggle](https://www.kaggle.com/datasets/sartajbhuvaji/brain-tumor-classification-mri). 

The data consists of MRI scans categorized into the following four classes:
* **Glioma Tumor**
* **Meningioma Tumor**
* **Pituitary Tumor**
* **No Tumor** (Healthy Brain)
