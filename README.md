# Brain Tumor MRI Classification using Vision Transformer (ViT)

## Project Overview

This project focuses on classifying brain MRI images into four categories using Deep Learning and a Vision Transformer (ViT) architecture.

The objective is to build an image classification model that can identify different brain tumor categories from MRI scans.

The project uses transfer learning with a pretrained Vision Transformer and fine-tuning to improve classification performance.

**This project is intended for educational and research purposes only. It is not a medical diagnostic tool.**

## Dataset

**Dataset:** Brain Tumor MRI Dataset  
**Source:** Kaggle – [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

The dataset contains four categories:

1. Glioma
2. Meningioma
3. No Tumor
4. Pituitary

The dataset is organized into Training and Testing directories.

## Technologies Used

- Python
- TensorFlow
- Keras
- KerasHub
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Vision Transformer (ViT)
- Deep Learning
- Transfer Learning

## Model Architecture

This project uses a pretrained Vision Transformer (ViT-Base Patch16 224) architecture.

**Model configuration:**
- Architecture: Vision Transformer
- Backbone: ViT-Base
- Patch Size: 16 × 16
- Input Image Size: 224 × 224
- Batch Size: 8
- Framework: TensorFlow and Keras

### Training Approach

The model was developed using transfer learning.

The training process included:

1. MRI image preprocessing and resizing.
2. Data augmentation.
3. Loading a pretrained Vision Transformer.
4. Freezing the pretrained backbone initially.
5. Fine-tuning the final transformer encoder block.
6. Training and evaluating the classification model.

## Model Performance

The final model was evaluated using the testing dataset.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 73.06% |
| Precision | 72.72% |
| Recall | 73.06% |
| F1-Score | 71.95% |
| ROC-AUC | 0.9011 |

The reported Precision, Recall and F1-Score are macro-averaged metrics. ROC-AUC represents the macro One-vs-Rest score.

## Project Features

- Brain MRI image classification into four categories.
- Vision Transformer-based image classification.
- Transfer learning and fine-tuning.
- Image preprocessing and augmentation.
- Training and validation performance visualization.
- Confusion matrix.
- Classification performance evaluation.
- Multiclass ROC-AUC analysis.
- Class-wise performance visualization.
- Gradient-based input saliency visualization.
- Misclassified MRI image analysis.

## Project Visualizations

The `images/` directory contains the visual outputs generated during the project.

| Visualization | File |
|---|---|
| Augmented MRI Images | `agumented_mri_images.png` |
| Class Distribution | `class_distribution.png` |
| MRI Class Distribution | `MRI_class_distribution.png` |
| Sample MRI Images | `sample_MRI_images.png` |
| Training History | `vit_training_history.png` |
| Confusion Matrix | `vit_confusiion_matrix.png` |
| Multiclass ROC-AUC | `vit_multiclass_roc_auc.png` |
| Class-wise Performance | `vit_classwise_performance.png` |
| Gradient Saliency | `gradient_saliency.png` |
| Misclassified MRI Images | `misclassified_mri_images.png` |

## Trained Model

The final trained Vision Transformer model is hosted on Hugging Face.

**Model Repository:**

[Brain Tumor ViT Classifier – Hugging Face](https://huggingface.co/varuuun01/brain-tumor-vit-classifier)

**Model File:** `Brain_Tumor_ViT_Final.keras`

The trained model can be accessed from the Hugging Face repository.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/Brain-Tumor-MRI-Classification.git
```

### 2. Navigate to the Project Directory

```bash
cd Brain-Tumor-MRI-Classification
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the environment on Windows:

```powershell
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the Dataset

Download the Brain Tumor MRI Dataset from Kaggle and organize it into the following structure:

```text
brain tumor project_dataset/
│
├── Training/
│   ├── glioma/
│   ├── meningioma/
│   ├── notumor/
│   └── pituitary/
│
└── Testing/
    ├── glioma/
    ├── meningioma/
    ├── notumor/
    └── pituitary/
```

### 6. Run the Notebook

Open the Jupyter Notebook:

`Brain_Tumor_MRI_Classification.ipynb`

Run the notebook cells to explore preprocessing, training, evaluation and visualizations.

## Repository Structure

```text
Brain_Tumor_MRI_Classification/
│
├── images/
│   ├── agumented_mri_images.png
│   ├── class_distribution.png
│   ├── gradient_saliency.png
│   ├── misclassified_mri_images.png
│   ├── MRI_class_distribution.png
│   ├── sample_MRI_images.png
│   ├── vit_classwise_performance.png
│   ├── vit_confusiion_matrix.png
│   ├── vit_multiclass_roc_auc.png
│   └── vit_training_history.png
│
├── Brain_Tumor_MRI_Classification.ipynb
├── Brain_Tumor_ViT_Final.keras
├── best_vit_model.keras
├── README.md
├── requirements.txt
└── .gitignore
```

*Note: The trained model files are hosted separately on Hugging Face rather than included in the regular GitHub upload.*

## Future Improvements

- Experiment with additional Vision Transformer configurations.
- Improve classification performance through hyperparameter optimization.
- Explore ensemble learning approaches.
- Evaluate model generalization on additional MRI datasets.
- Develop a user-friendly web application for model demonstration.

## Author

**Varun Kumar**

Hugging Face: [varuuun01](https://huggingface.co/varuuun01)

## Disclaimer

This project is developed for academic, educational and research purposes.

The model predictions should not be considered medical advice or used as a substitute for professional medical diagnosis.
