#  CNN-Learning-Lab
### Deep Learning | Computer Vision | CNN Experiments

A practical learning and experimentation repository dedicated to Convolutional Neural Networks (CNNs), Deep Learning and Computer Vision. This repository documents hands-on experiments involving image classification, image preprocessing, model development, training, evaluation and visualization using Python and TensorFlow/Keras.

The objective is to build a strong theoretical and practical foundation in Computer Vision through reproducible experiments, notebook-based projects and systematic model evaluation.

---

##  Repository Overview

**CNN-Learning-Lab** is an evolving collection of practical Deep Learning projects designed to explore how neural networks learn from visual data.

The repository focuses on implementing, understanding and evaluating CNN-based architectures rather than simply using pretrained models or treating model predictions as black-box outputs.

Projects are developed primarily using Google Colab, Python, TensorFlow and Keras, with datasets sourced from public platforms such as Kaggle.

###  Objectives

- Understand the fundamentals of Convolutional Neural Networks.
- Explore image preprocessing and data preparation techniques.
- Implement CNN architectures from scratch.
- Experiment with data augmentation.
- Understand training, validation and testing workflows.
- Analyze model performance using appropriate evaluation metrics.
- Explore overfitting, generalization and model optimization.
- Develop practical Computer Vision projects.
- Explore advanced techniques such as Transfer Learning and Explainable AI.

---

##  Current Project: Blood Cell Classification using CNN

The first project in this repository explores the classification of microscopic white blood cell images using a custom Convolutional Neural Network built with TensorFlow and Keras.

The model is trained to classify images into four white blood cell categories.

### Cell Categories

| Class | Description |
|---|---|
| Eosinophil | White blood cell associated with immune responses, including allergic reactions and parasite defense. |
| Lymphocyte | White blood cell involved in adaptive immune responses. |
| Monocyte | White blood cell involved in immune defense and cellular cleanup. |
| Neutrophil | White blood cell involved in responding to infections and inflammation. |

### Project Workflow

1. Download the dataset directly from Kaggle using the Kaggle API.
2. Extract and inspect the dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Visualize image samples and class distributions.
5. Prepare image paths and numerical labels.
6. Resize images and prepare TensorFlow data pipelines.
7. Apply image augmentation.
8. Build a custom CNN architecture.
9. Compile and train the model.
10. Monitor training and validation performance.
11. Evaluate the model on test data.
12. Generate a classification report and confusion matrix.
13. Perform predictions on uploaded images.
14. Visualize predicted class probabilities.
15. Save the trained model for future use.

---

##  Dataset Information

**Dataset Name:** Blood Cell Images

**Dataset Creator / Kaggle Publisher:** Paul Mooney

**Dataset Source:** Kaggle

**Dataset Link:**  
https://www.kaggle.com/datasets/paultimothymooney/blood-cells

The dataset contains microscopic images of four white blood cell categories:

- Eosinophil
- Lymphocyte
- Monocyte
- Neutrophil

The Kaggle dataset description reports approximately 12,500 augmented images, along with an additional collection of original images with annotations.

The dataset is used for educational image classification experimentation.

### Dataset Access

The dataset is downloaded directly within Google Colab using the Kaggle API. The notebook does not require manually downloading and uploading the dataset archive.

Users must configure their own Kaggle API credentials to access the dataset.

---

##  Technologies & Libraries

| Technology | Application |
|---|---|
| Python | Programming language |
| Google Colab | Cloud notebook environment |
| Kaggle API | Dataset acquisition |
| TensorFlow | Deep Learning framework |
| Keras | Neural network construction and training |
| NumPy | Numerical computing |
| Pandas | Data organization and analysis |
| Matplotlib | Data and training visualization |
| Seaborn | Statistical visualization |
| PIL / Pillow | Image processing |
| Scikit-learn | Evaluation metrics and data splitting |

---

##  CNN Architecture

The project implements a custom CNN using TensorFlow/Keras.

### Architecture Overview

```text
Input Image (128 × 128 × 3)
        │
        ▼
Data Augmentation
        │
        ▼
Rescaling (1/255)
        │
        ▼
Convolutional Block 1
Conv2D (32 filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Convolutional Block 2
Conv2D (64 filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Convolutional Block 3
Conv2D (128 filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Convolutional Block 4
Conv2D (256 filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Global Average Pooling
        │
        ▼
Dense (128 units, ReLU)
        │
        ▼
Dropout (0.5)
        │
        ▼
Dense (4 units, Softmax)
        │
        ▼
Predicted Blood Cell Class
```

### Architecture Components

**Conv2D:** Extracts spatial features from images through learnable convolutional filters.

**ReLU:** Introduces non-linearity to the network.

**Batch Normalization:** Helps stabilize the training process.

**MaxPooling2D:** Reduces spatial dimensions while retaining important feature information.

**Global Average Pooling:** Reduces feature maps into a compact feature representation.

**Dense:** Learns relationships between extracted features for classification.

**Dropout:** Helps reduce overfitting during training.

**Softmax:** Produces a probability distribution across the four classes.

---

##  Experimental Configuration

| Parameter | Configuration |
|---|---|
| Input Image Size | 128 × 128 |
| Input Channels | 3 (RGB) |
| Number of Classes | 4 |
| Batch Size | 32 |
| Maximum Epochs | 30 |
| Optimizer | Adam |
| Initial Learning Rate | 0.001 |
| Loss Function | Sparse Categorical Crossentropy |
| Activation Function | ReLU |
| Output Activation | Softmax |
| Data Augmentation | Random horizontal flip, vertical flip and rotation |
| Early Stopping | Enabled |
| Learning Rate Scheduling | ReduceLROnPlateau |
| Model Checkpointing | Enabled |

The experimental parameters may be modified to compare different training configurations and model performance.

---

##  Model Evaluation

The model is evaluated using multiple metrics to provide a more comprehensive understanding of its performance.

### Evaluation Metrics

- **Accuracy:** Overall proportion of correctly classified images.
- **Precision:** Measures the correctness of positive predictions for a class.
- **Recall:** Measures the ability to identify samples belonging to a class.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Visualizes class-wise correct and incorrect predictions.

### Visualizations

The notebook includes:

- Class distribution plot
- Sample image visualization
- Augmentation examples
- CNN architecture visualization
- Training accuracy graph
- Validation accuracy graph
- Training loss graph
- Validation loss graph
- Confusion matrix
- Prediction probability chart

Actual results will be documented after training and evaluation.

---

##  Repository Structure

```text
CNN-Learning-Lab/
│
├── README.md
│
├── projects/
│   │
│   └── blood-cell-classification/
│       │
│       ├── blood_cell_classification_cnn.ipynb
│       ├── README.md
│       ├── results/
│       │   ├── training_accuracy.png
│       │   ├── training_loss.png
│       │   ├── confusion_matrix.png
│       │   └── prediction_examples.png
│       │
│       └── models/
│           └── README.md
│
├── experiments/
│   └── README.md
│
└── resources/
    └── README.md
```

*The structure will evolve as additional projects and experiments are added.*

---

##  Getting Started

### 1. Open the Notebook

The project is designed to run in Google Colab.

Open the notebook and select a GPU runtime if available.

### 2. Configure Kaggle API Credentials

Create a Kaggle API token through your Kaggle account settings.

Upload the `kaggle.json` file into the Colab runtime and configure the API credentials.

### 3. Download the Dataset

The notebook uses the Kaggle API to download and extract the dataset directly into the Colab environment.

### 4. Run the Notebook

Execute the notebook cells sequentially to perform:

- Dataset preparation
- Image preprocessing
- CNN construction
- Model training
- Evaluation
- Prediction

### 5. Experiment

Modify the model architecture, image size, batch size, augmentation and training parameters to explore their impact on model performance.

---

##  Future Development

Planned experiments and extensions:

- [ ] CNN architecture comparisons
- [ ] Transfer Learning using MobileNetV2
- [ ] Transfer Learning using ResNet
- [ ] EfficientNet experiments
- [ ] Grad-CAM visualization
- [ ] Hyperparameter tuning
- [ ] Advanced data augmentation
- [ ] Improved dataset splitting and leakage analysis
- [ ] Model comparison and benchmarking
- [ ] Additional blood cell datasets
- [ ] Disease-specific research datasets with appropriate labels
- [ ] Object detection experiments
- [ ] Computer Vision deployment using Flask or Django

---

##  Limitations & Responsible Use

This project is an educational Deep Learning experiment using publicly available blood cell images.

The model classifies four white blood cell categories. It does **not** classify cancer, diagnose diseases, or determine whether a blood sample is medically normal or abnormal.

Model performance on this dataset does not establish clinical validity or generalization to real-world laboratory environments.

The dataset contains augmented images, which may introduce risks of data leakage or overly optimistic evaluation if similar images are distributed across training and testing sets. Evaluation results must be interpreted carefully.

This project is not intended for clinical decision-making, medical diagnosis or patient management.

---

##  Dataset & References

- **Kaggle Dataset:** Blood Cell Images — Paul Mooney  
  https://www.kaggle.com/datasets/paultimothymooney/blood-cells

- **Original dataset acknowledgement referenced by the Kaggle dataset:** BCCD Dataset  
  https://github.com/Shenggan/BCCD_Dataset

Dataset access, attribution and licensing requirements should be verified against the dataset provider's current terms before redistribution.

---

##  About This Repository

CNN-Learning-Lab is a personal learning and experimentation initiative focused on building practical knowledge of Deep Learning, Computer Vision and image-based machine learning systems.

The repository will evolve as new experiments, implementations and research-oriented learning projects are added.

**Learning. Experimenting. Building.**

---

*This repository is intended for educational purposes and experimentation. It is not a medical or clinical application.*
