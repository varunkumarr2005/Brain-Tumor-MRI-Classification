# Brain Tumor MRI Classification Using Vision Transformer (ViT)

## Project Overview

This project uses Deep Learning and a Vision Transformer (ViT) architecture to classify brain MRI images into four categories:

1. Glioma
2. Meningioma
3. No Tumor
4. Pituitary

The objective is to develop an automated image classification model using transfer learning and fine-tuning to identify different brain tumor categories from MRI images.

**Note:** This is an educational machine learning project and is not intended for clinical diagnosis.

## Technologies Used

- Python
- TensorFlow
- Keras
- KerasHub
- Vision Transformer (ViT)
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- VS Code

## Dataset

**Dataset:** Brain Tumor MRI Dataset

**Source:** [Kaggle – Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

The dataset contains four categories:

- Glioma
- Meningioma
- No Tumor
- Pituitary

The project uses separate Training and Testing directories.

The test dataset contains 1,600 MRI images.

## Model Architecture

The project uses a pretrained Vision Transformer (ViT) model with transfer learning.

### Training Approach

- Pretrained ViT backbone.
- Transfer learning with a classification head.
- Fine-tuning of the final transformer encoder block.
- Image resizing to 224 × 224.
- Batch size of 8.
- Data augmentation.
- Adam optimizer.
- Sparse categorical cross-entropy loss.
- Early stopping.
- Model checkpointing.

## Model Performance

The final evaluated model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 73.06% |
| Precision (Macro) | 72.72% |
| Recall (Macro) | 73.06% |
| F1-Score (Macro) | 71.95% |
| ROC-AUC (Macro) | 0.9011 |

These results were obtained from the test dataset. Performance may vary with different datasets and evaluation conditions.

## Project Features

- Four-class brain MRI classification.
- Vision Transformer architecture.
- Transfer learning and fine-tuning.
- Training and validation performance visualization.
- Confusion matrix.
- Classification report.
- Class-wise performance analysis.
- Multiclass ROC-AUC evaluation.
- Gradient-based input saliency visualization.
- Misclassified MRI image analysis.
- Saved trained model.

## Visualizations

The project includes visualizations such as:

- Class distribution.
- Sample MRI images.
- Training accuracy and loss.
- Confusion matrix.
- Class-wise performance.
- Multiclass ROC curves.
- Gradient-based saliency maps.
- Misclassified MRI images.

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project:

```bash
cd Brain-Tumor-MRI-Classification
```

Install the required libraries:

```bash
pip install tensorflow keras keras-hub numpy pandas matplotlib scikit-learn
```

Open the Jupyter Notebook in VS Code and execute the cells.

**Dataset setup:** Download the Kaggle dataset and place the extracted Training and Testing folders in the project directory, matching the paths used in the notebook.

## Saved Model

Final trained model:

`Brain_Tumor_ViT_Final.keras`

The saved model can be loaded using:

```python
import tensorflow as tf

model = tf.keras.models.load_model(
    "Brain_Tumor_ViT_Final.keras"
)
```

## Future Improvements

- K-fold cross-validation.
- Test-time augmentation.
- Hyperparameter optimization.
- Improved model performance.
- Additional explainability techniques.
- Deployment using Streamlit.

## Author

**Varun Kumar**

Machine Learning and Deep Learning Project

## Disclaimer

This project is developed for educational and research purposes only. Predictions should not be used as a substitute for professional medical examination or diagnosis.