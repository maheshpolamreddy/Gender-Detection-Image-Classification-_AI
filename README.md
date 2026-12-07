# PRAICP-1001 | Gender Image Classification

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

PRAICP-1001 is a Computer Vision and Machine Learning capstone project developed as part of the DataMites AI Engineer Internship Program.

The project explores supervised binary image classification using predefined Man and Woman dataset labels through image preprocessing, feature extraction, machine learning benchmarking, hyperparameter tuning and comprehensive performance evaluation.

## 🎯 Project Objectives

- Understand and analyze image dataset characteristics.
- Perform comprehensive Exploratory Data Analysis (EDA).
- Identify duplicate, conflicting and low-quality images.
- Apply image preprocessing and feature extraction techniques.
- Compare multiple machine learning classification benchmarks.
- Evaluate model performance using statistical and classification metrics.
- Ensure experimental reproducibility and responsible AI practices.

## 📊 Dataset Overview

| Description | Count |
|---|---:|
| Total original images | 2,307 |
| Man-labelled images | 1,173 |
| Woman-labelled images | 1,134 |
| Excluded images | 133 |
| Final eligible images | 2,174 |
| Training images | 1,521 |
| Validation images | 326 |
| Testing images | 327 |

The dataset is approximately balanced across the two predefined classes.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| OpenCV | Image processing |
| Pillow | Image loading and validation |
| Scikit-learn | Machine learning and evaluation |
| Matplotlib | Data visualization |
| Jupyter Notebook | Development and experimentation |

## ⚙️ Project Workflow

```text
Dataset Collection
        ↓
Data Validation and Cleaning
        ↓
Exploratory Data Analysis
        ↓
Image Preprocessing
        ↓
Feature Extraction
        ↓
Dataset Partitioning
        ↓
Machine Learning Benchmarking
        ↓
Hyperparameter Tuning
        ↓
Model Evaluation
        ↓
Statistical Analysis
        ↓
Results and Conclusion
```

## 🔍 Exploratory Data Analysis

The project examines:

- Class distribution
- Image dimensions and aspect ratios
- Brightness and contrast
- Image sharpness and saturation
- Exact and near-duplicate images
- Low-resolution images
- Data-cleaning impact
- Training, validation and testing distributions

## 🧹 Data Preprocessing

The preprocessing methodology includes:

- Image validation
- Duplicate detection
- Conflicting-label identification
- Low-resolution image filtering
- RGB and grayscale conversion
- Aspect-ratio preservation
- Image resizing and padding
- Feature normalization

## 🧠 Feature Engineering

### Histogram of Oriented Gradients (HOG)

HOG represents image structures through local gradient orientations and edge information.

### Principal Component Analysis (PCA)

PCA provides dimensionality reduction for high-dimensional feature representations.

### Image Quality Features

Brightness, contrast, sharpness and other image statistics are examined as supplementary benchmark features.

## 🤖 Machine Learning Models

The project documents and compares the following classification approaches:

1. Majority-Class Baseline
2. Logistic Regression
3. Gradient Boosting
4. HOG + Logistic Regression
5. PCA + RBF Support Vector Machine

## 📈 Model Performance Comparison

| Model | Historical Test Balanced Accuracy |
|---|---:|
| **HOG + Logistic Regression** | **91.12%** |
| PCA + RBF SVM | 86.23% |
| Quality Features + Logistic Regression | 60.54% |
| Quality Features + Gradient Boosting | 59.24% |
| Majority-Class Baseline | 50.00% |

## 🏆 Best Reported Benchmark

**HOG + Logistic Regression**

| Evaluation Metric | Result |
|---|---:|
| Cross-validation balanced accuracy | 92.03% |
| Validation balanced accuracy | 90.18% |
| Historical test balanced accuracy | 91.12% |
| Macro precision | 91.15% |
| Macro recall | 91.12% |
| Macro F1-score | 91.13% |
| ROC-AUC | 97.64% |
| Average precision | 97.72% |

These results represent agreement with the dataset-provided class labels.

## 📉 Model Evaluation

The evaluation framework includes:

- Five-fold cross-validation
- Hyperparameter search analysis
- Confusion matrix
- Classification report
- Balanced accuracy
- Precision and recall
- F1-score
- ROC-AUC curve
- Precision-recall curve
- Bootstrap confidence intervals
- Statistical error analysis

## ✨ Key Project Highlights

- Comprehensive end-to-end computer vision research workflow.
- Systematic image-quality assessment.
- Exact and near-duplicate detection.
- Dataset fingerprint verification.
- Multiple machine learning benchmark comparisons.
- Detailed hyperparameter documentation.
- Reproducible experimental methodology.
- Statistical performance analysis.
- Responsible AI and limitation documentation.

## 📂 Repository Structure

```text
PRAICP-1001-Image-Classification/
│
├── PRAICP_1001_Final_Classification_Analysis_V2.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── reports/
    ├── Final_Validation_Report.md
    ├── Candidate_Project_Analysis.md
    └── Requirement_Traceability.csv
```

## 🚀 Getting Started

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 3. Open the Project Notebook

```text
PRAICP_1001_Final_Classification_Analysis_V2.ipynb
```

An authorized copy of the original dataset is required to reproduce the experiments.

## 🔐 Dataset Privacy

The original facial-image dataset is not included in this repository because its redistribution permissions have not been established.

## ⚠️ Limitations

- The classification metrics measure agreement with predefined dataset labels.
- Actual gender identity cannot be reliably established from facial appearance.
- Subject-level independence has not been fully verified.
- External dataset generalization remains unverified.
- The historical test partition has previously been inspected.
- Deep learning architectures are discussed theoretically rather than experimentally implemented.
- Individual-image gender prediction and production deployment are outside the implemented research scope.

## 🎓 Skills Demonstrated

- Python Programming
- Machine Learning
- Computer Vision
- Exploratory Data Analysis
- Image Processing
- Feature Engineering
- Hyperparameter Tuning
- Model Evaluation
- Statistical Analysis
- Data Quality Management
- Responsible AI
- Technical Documentation

## 📝 Conclusion

This project demonstrates a structured computer vision and machine learning research workflow, from raw image validation to comprehensive classification benchmark evaluation.

The HOG and Logistic Regression approach achieved the highest reported historical test balanced accuracy of 91.12%, demonstrating its effectiveness in representing and classifying the supplied dataset labels within the evaluated experimental setting.

## 🙏 Acknowledgements

- DataMites AI Engineer Internship Program
- PRAICP-1001 Capstone Project
- Open-source Python and Machine Learning Community

---

**Developed as part of the AI Engineer Internship Program.**

⭐ If you find this project informative, consider starring the repository.
