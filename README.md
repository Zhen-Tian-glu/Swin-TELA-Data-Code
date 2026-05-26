# Swin-TELA-Data-Code
Data and code links for "Swin-TELA: A Swin Transformer with Efficient Local Attention for Brain Disease Medical Image Classification"
# Swin-TELA: Data and Code Information

This repository contains information about datasets and code related to the study:

**"Swin-TELA: A Swin Transformer with Efficient Local Attention for Brain Disease Medical Image Classification"**

*Authors: Ming Deng, Zhen Tian, Huilin Zheng*, *et al.*

## 📁 Datasets

Four public datasets were used in this study:

### 1. Brain Stroke CT Dataset
- **Source**: Kaggle  
- **Link**: https://www.kaggle.com/datasets/ozguraslank/brain-stroke-ct-dataset
- **Description**: Contains 6,653 brain CT images categorized into normal, hemorrhagic stroke, and ischemic stroke.
- **Citation**: Aslan O. Brain-Stroke-CT-Dataset [dataset], Kaggle, 2025.

### 2. Brain Tumor MRI Dataset  
- **Source**: Kaggle
- **Link**: https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset
- **Description**: Contains 7,023 brain MRI images spanning four categories: glioma, meningioma, normal, and pituitary tumor.
- **Citation**: Nickparvar M. Brain Tumor MRI Dataset [dataset], Kaggle, 2025.
- 
### 3. Lung Cancer CT Dataset
- **Source**: Kaggle
- **Link**: https://www.kaggle.com/datasets/rayhankhan831/lung-cancer-ct-scan-image-for-federated-learning
- **Description**: Contains 3,206 CT images categorized into three classes: benign, malignant, and normal.
- **Citation: Khan R**. Lung Cancer CT scan image for Federated Learning [dataset], Kaggle, 2026.

### 4. Kidney Cancer CT Dataset
- **Source**: Kaggle
- **Link**: https://www.kaggle.com/datasets/jayaprakashpondy/kidney-cancer-image
- **Description**: Contains 7,306 CT images categorized into two classes: normal and tumor.
- **Citation**: Jayaprakashpondy. Kidney Cancer Image [dataset], Kaggle, 2023.

## 💻 Code Availability

The implementation code for the Swin-TELA model is available upon reasonable request from the corresponding author:
- **Huilin Zheng**: <zhl10143@163.com>

*(Code will be made publicly available upon paper acceptance.)*

## 📊 Preprocessing & Training Details

### Data Preprocessing
- All images were resized to 224×224 pixels
- Normalized using ImageNet mean and std
- Augmentation: random horizontal flipping, color jittering

### Model Architecture
- Backbone: Swin Transformer (Swin-T)
- Added module: Efficient Local Attention (ELA-Tiny)
- Hybrid loss: Focal Loss + Dice Loss

### Experimental Setup
- Framework: PyTorch
- Optimizer: SGD with momentum 0.9
- Learning rate: 3e-3 with cosine annealing
- Batch size: 2
- Epochs: 30

## 📝 How to Cite

If you use these data sources or refer to this repository, please cite our paper:

```bibtex
@article{deng2025swintela,
  title={Swin-TELA: A Swin Transformer with Efficient Local Attention for Brain Disease Medical Image Classification},
  author={Deng, Ming and Tian, Zhen and Zheng, Huilin and Liu, Manwen and Liang, Yingyi and Xie, Xiaolan and Zhou, Qinying},
  journal={Submitted to Biomedical Signal Processing and Control},
  year={2025}
}
