# Multi-Crop Plant Disease Classification

This repository contains deep learning notebooks for classifying plant/crop leaf diseases across multiple crop datasets. The project experiments with transfer learning models and ensemble/meta-learning classifiers to evaluate disease classification performance on different crops.

## Project Overview

Plant diseases can reduce crop quality and yield if they are not detected early. This project focuses on image-based plant disease classification using convolutional neural network feature extractors and machine learning classifiers.

The repository includes separate notebooks for different crop datasets:

- Apple leaf disease classification
- Mango leaf disease classification
- Tomato leaf disease classification
- Potato leaf disease classification
- Coffee leaf disease classification
- Durian leaf disease classification

## Repository Structure

```text
.
├── apple-ml_10_epoch.ipynb
├── durian_10Epoch.ipynb
├── mango-leaf_10_Epoch.ipynb
├── ml-coffee _10Epoch.ipynb
├── potato-10.ipynb
├── tomato-10 (1).ipynb
├── requirements.txt
└── README.md
```

## Models and Techniques Used

The notebooks include experiments with deep learning feature extractors and machine learning classifiers such as:

### Deep Learning Models

- MobileNetV2
- EfficientNetB0
- ShuffleNet
- SqueezeNet

### Machine Learning / Meta Classifiers

- Logistic Regression
- Support Vector Machine
- Random Forest
- Gradient Boosting

### Evaluation Metrics

The models are evaluated using common classification metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Classification report

## Installation

First, clone the repository:

```bash
git clone https://github.com/your-username/Multi-Crop-Plant-Disease-Classification.git
cd Multi-Crop-Plant-Disease-Classification
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Requirements

A sample `requirements.txt` file may include:

```txt
numpy
pandas
matplotlib
seaborn
scikit-learn
tensorflow
keras
opencv-python
Pillow
jupyter
notebook
```

## How to Run

Open Jupyter Notebook:

```bash
jupyter notebook
```

Then run any notebook based on the crop dataset you want to test, for example:

```text
apple-ml_10_epoch.ipynb
tomato-10 (1).ipynb
potato-10.ipynb
```

You can also run the notebooks in Google Colab or Kaggle Notebook.

## Dataset

The project uses multiple plant leaf disease image datasets. Each notebook is prepared for a specific crop dataset. The datasets should be downloaded separately and placed in the correct directory according to the path used inside each notebook.

Example dataset structure:

```text
dataset/
├── train/
│   ├── class_1/
│   ├── class_2/
│   └── class_3/
├── valid/
│   ├── class_1/
│   ├── class_2/
│   └── class_3/
└── test/
    ├── class_1/
    ├── class_2/
    └── class_3/
```

## Methodology

The general workflow of this project is:

1. Load plant leaf image dataset.
2. Preprocess and resize images.
3. Apply data augmentation where necessary.
4. Extract deep features using pretrained CNN models.
5. Train machine learning classifiers on extracted features.
6. Evaluate the performance using accuracy, classification report, and confusion matrix.
7. Compare model performance across different crop datasets.

## Results

The results vary across datasets and models. In general, pretrained CNN-based feature extraction combined with machine learning classifiers can provide strong classification performance for plant disease detection tasks.

A results table can be added here after finalizing all experiments:

| Dataset | Best Model | Accuracy | Precision | Recall | F1-score |
|---|---|---:|---:|---:|---:|
| Apple | To be added | To be added | To be added | To be added | To be added |
| Mango | To be added | To be added | To be added | To be added | To be added |
| Tomato | To be added | To be added | To be added | To be added | To be added |
| Potato | To be added | To be added | To be added | To be added | To be added |
| Coffee | To be added | To be added | To be added | To be added | To be added |
| Durian | To be added | To be added | To be added | To be added | To be added |

## Future Work

Possible future improvements include:

- Training for more epochs to improve model performance.
- Adding more crop disease datasets.
- Performing hyperparameter tuning.
- Building a web or mobile application for real-time disease prediction.
- Comparing additional pretrained models such as ResNet, DenseNet, Inception, and Vision Transformer.
- Deploying the best-performing model using Flask, FastAPI, Streamlit, or Gradio.

## Author

**Ratul Podder**  
Department of Computer Science and Engineering  
East West University

## License

This project is for academic and research purposes.
