#  Blood Cell Classification using CNN

<img width="1278" height="640" alt="Blood Cell Classification using CNN_1" src="https://github.com/user-attachments/assets/19e0e406-f790-4506-b565-64c2f93d7e05" />

### Deep Learning | Computer Vision | Image Classification

A Deep Learning image classification project implementing a custom Convolutional Neural Network (CNN) to classify microscopic white blood cell images into four categories: Eosinophils, Lymphocytes, Monocytes and Neutrophils.

Developed using Python, TensorFlow/Keras and Google Colab, this project explores the complete Computer Vision workflow, including dataset acquisition, exploratory data analysis, preprocessing, augmentation, CNN development, model training, evaluation and prediction.


<img width="1663" height="966" alt="Screenshot (5244)" src="https://github.com/user-attachments/assets/ff5a69f0-10c7-4e9f-818d-74dad7ca88c8" />

---

##  Project Overview

This project demonstrates the implementation of a custom CNN for multiclass image classification using microscopic blood cell images obtained from Kaggle.

The objective is to explore how Convolutional Neural Networks learn visual features from images and use those features to distinguish between different cell categories.

The experiment covers a complete image classification pipeline, from dataset preparation to model evaluation and custom image prediction.

###  Project Objectives

- Explore a real-world image classification dataset.
- Perform Exploratory Data Analysis (EDA).
- Prepare and preprocess image data.
- Implement data augmentation.
- Build a custom CNN architecture using TensorFlow/Keras.
- Train and validate the neural network.
- Evaluate performance using classification metrics.
- Visualize training performance and model predictions.
- Understand CNN feature extraction and image classification.

---

##  Classification Categories

The model classifies images into four white blood cell categories:

| Cell Type | Description |
|---|---|
| Eosinophil | White blood cell associated with immune responses, including allergic reactions and parasite defense. |
| Lymphocyte | White blood cell involved in adaptive immune responses. |
| Monocyte | White blood cell involved in immune defense and cellular cleanup. |
| Neutrophil | White blood cell involved in responding to infections and inflammation. |



<img width="3840" height="1199" alt="Classification Category" src="https://github.com/user-attachments/assets/bcdc665e-953d-429b-b38f-66e1d42e6642" />

---

##  Dataset

**Dataset Name:** Blood Cell Images

**Dataset Publisher:** Paul Mooney

**Platform:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/paultimothymooney/blood-cells

The dataset contains microscopic images of four white blood cell categories.

The Kaggle dataset description reports approximately 12,500 augmented images and also describes a collection of original images with annotations.

### Dataset Classes

- Eosinophil
- Lymphocyte
- Monocyte
- Neutrophil

### Dataset Acquisition

The dataset is downloaded directly into Google Colab using the Kaggle API.

The notebook includes the steps for configuring Kaggle credentials, downloading the dataset, extracting the archive and preparing the images for training.

The dataset is not redistributed in this repository.

---

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Cloud development and GPU environment |
| Kaggle API | Dataset download |
| TensorFlow | Deep Learning framework |
| Keras | CNN construction and training |
| NumPy | Numerical operations |
| Pandas | Dataset organization and analysis |
| Matplotlib | Visualization |
| Seaborn | Statistical visualization |
| Pillow (PIL) | Image processing |
| Scikit-learn | Data splitting and evaluation metrics |

---

##  Project Workflow

The project follows the workflow below:

1. Configure the Kaggle API.
2. Download the dataset directly into Google Colab.
3. Extract and inspect the dataset.
4. Perform exploratory data analysis.
5. Visualize class distributions and image samples.
6. Encode class labels.
7. Prepare training, validation and testing datasets.
8. Resize images to 128 × 128 pixels.
9. Build TensorFlow data pipelines.
10. Apply data augmentation.
11. Build a custom CNN.
12. Compile and train the model.
13. Monitor training and validation performance.
14. Evaluate the model using test data.
15. Generate a classification report and confusion matrix.
16. Test the model using uploaded images.
17. Visualize prediction probabilities.
18. Save the trained model.

---

##  CNN Architecture

The model uses a custom Convolutional Neural Network built with TensorFlow/Keras.

### Architecture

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
Conv2D (32 Filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Conv2D (64 Filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Conv2D (128 Filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Conv2D (256 Filters, 3×3)
Batch Normalization
MaxPooling2D
        │
        ▼
Global Average Pooling
        │
        ▼
Dense (128, ReLU)
        │
        ▼
Dropout (0.5)
        │
        ▼
Dense (4, Softmax)
        │
        ▼
Predicted Class
```

### Architecture Components

| Component | Function |
|---|---|
| Conv2D | Extracts image features through convolutional filters. |
| ReLU | Introduces non-linearity. |
| Batch Normalization | Helps stabilize training. |
| MaxPooling2D | Reduces spatial dimensions. |
| GlobalAveragePooling2D | Converts feature maps into a compact feature vector. |
| Dense | Learns relationships between extracted features. |
| Dropout | Helps reduce overfitting. |
| Softmax | Produces class probabilities. |

---

##  Model Configuration

| Parameter | Value |
|---|---|
| Input image size | 128 × 128 |
| Input channels | 3 (RGB) |
| Number of classes | 4 |
| Batch size | 32 |
| Maximum epochs | 30 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | Sparse categorical crossentropy |
| Activation | ReLU |
| Output activation | Softmax |
| Data augmentation | Horizontal flip, vertical flip and rotation |
| Early stopping | Enabled |
| Learning rate reduction | Enabled |
| Model checkpointing | Enabled |

These settings represent the initial experimental configuration and may be modified during further experiments.

---

##  Training Performance

Training and validation accuracy and loss are visualized throughout the training process.

The visualization helps monitor learning behavior, convergence and potential overfitting.

### Accuracy & Loss

<img width="1933" height="733" alt="TRaining Performance" src="https://github.com/user-attachments/assets/64f1b8a4-671b-497c-8e2b-2c56bb0ac146" />


The graph illustrates the training and validation accuracy and loss curves across the training epochs.

The visualization includes the best validation accuracy epoch and the lowest validation loss epoch.

*The graph will be updated after the model has been trained.*

---

##  Evaluation Metrics

The model is evaluated using the following metrics:

- **Accuracy:** Overall proportion of correctly classified images.
- **Precision:** Correctness of predictions for each class.
- **Recall:** Ability to identify samples belonging to each class.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Class-wise prediction analysis.

### Confusion Matrix

The confusion matrix visualizes the distribution of correct and incorrect predictions across the four classes.

<img width="891" height="704" alt="Confusion Matrix" src="https://github.com/user-attachments/assets/bdd66373-0c6a-45f1-ab50-1283ffce0bea" />




---

##  Prediction Examples

The trained model supports prediction on uploaded images.

The notebook allows users to:

- Upload a blood cell image.
- Preprocess the image.
- Perform inference using the trained CNN.
- Display the predicted cell category.
- View predicted probabilities for all four classes.

### Prediction Visualization

<img width="568" height="703" alt="prediction_example" src="https://github.com/user-attachments/assets/b1ed196f-b89b-4cb3-9995-5a0a72d9cf28" />




---

##  Getting Started

### 1. Open the Notebook

Open the notebook in Google Colab:

`blood_cell_classification_cnn.ipynb`

Select a GPU runtime if available.

### 2. Configure Kaggle

Create a Kaggle API token through your Kaggle account settings and upload the `kaggle.json` file into your Colab runtime.

The notebook includes the necessary API configuration steps.

### 3. Download the Dataset

The dataset is downloaded and extracted directly through the Kaggle API.

No manual dataset upload is required.

### 4. Execute the Notebook

Run the notebook cells sequentially to:

- Explore the dataset.
- Prepare the images.
- Train the CNN.
- Evaluate model performance.
- Generate visualizations.
- Test predictions.

### 5. Experiment

Experiment with:

- CNN architecture.
- Image size.
- Batch size.
- Learning rate.
- Number of epochs.
- Data augmentation.
- Optimizers.
- Regularization techniques.

---

##  Repository Structure

```text
blood-cell-classification-cnn/
│
├── README.md
├── blood_cell_classification_cnn.ipynb
│
└── results/
    ├── training_performance.png
    ├── confusion_matrix.png
    ├── prediction_examples.png
    └── cnn_architecture.png
```

---

##  Limitations

This project is an educational Deep Learning experiment involving publicly available microscopic blood cell images.

The CNN classifies four white blood cell categories. It does not detect cancer, diagnose disease or determine whether blood samples are medically normal or abnormal.

Dataset augmentation, image-level data leakage and differences between laboratory datasets and real-world clinical images may influence model performance.

The results are not clinical validation and should not be used for medical diagnosis or decision-making.

---

##  Dataset Reference

Mooney, Paul. *Blood Cell Images*. Kaggle.

https://www.kaggle.com/datasets/paultimothymooney/blood-cells

Dataset access, attribution and licensing requirements should be verified against the original dataset provider's terms.

---

##  Author

A practical Deep Learning and Computer Vision learning project exploring image classification, CNN architectures, preprocessing and model evaluation.

---

**Learning | Experimentation | Computer Vision | Deep Learning**

*This project is intended for educational and experimental purposes only. It is not a medical diagnostic system.*
