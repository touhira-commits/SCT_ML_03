\# **Cat vs Dog Image Classification using Support Vector Machine (SVM)**



\## Overview



This project implements a Support Vector Machine (SVM) model to classify images of cats and dogs. The model uses image preprocessing and Histogram of Oriented Gradients (HOG) feature extraction to convert images into numerical feature vectors before training an SVM classifier.



This project was completed as \*\*Task 3\*\* of the \*\*SkillCraft Technology Machine Learning Internship\*\*.



\---



\## Objective



The objective of this project is to build an image classification model capable of accurately distinguishing between cat and dog images using Machine Learning techniques.



\---



\## Dataset



\*\*Dataset:\*\* Dogs vs Cats Dataset



Dataset Structure:



```text

PetImages/

├── Cat/

│   ├── 0.jpg

│   ├── 1.jpg

│   └── ...

└── Dog/

&#x20;   ├── 0.jpg

&#x20;   ├── 1.jpg

&#x20;   └── ...

```



Each image belongs to one of two categories:



\- Cat (Label = 0)

\- Dog (Label = 1)



\---



\## Technologies Used



\- Python

\- NumPy

\- OpenCV

\- Scikit-Image

\- Scikit-Learn

\- Matplotlib

\- tqdm



\---



\## Project Workflow



\### 1. Data Loading



\- Loaded images from Cat and Dog folders.

\- Assigned labels to each image.



\### 2. Image Preprocessing



\- Resized images to 128×128 pixels.

\- Converted images to grayscale.

\- Removed corrupted images using exception handling.



\### 3. Feature Extraction



Used \*\*Histogram of Oriented Gradients (HOG)\*\* to extract important visual features from images.



Benefits of HOG:



\- Captures edge information

\- Detects object shapes

\- Reduces dimensionality



\### 4. Train-Test Split



Dataset was split into:



\- 80% Training Data

\- 20% Testing Data



\### 5. Model Training



Trained a \*\*Linear Support Vector Machine (LinearSVC)\*\* classifier on extracted HOG features.



\### 6. Model Evaluation



Evaluated performance using:



\- Classification Report

\- Confusion Matrix

\- Accuracy Metrics



\---



\## Model Architecture



```text

Input Image

&#x20;    ↓

Resize (128×128)

&#x20;    ↓

Grayscale Conversion

&#x20;    ↓

HOG Feature Extraction

&#x20;    ↓

Linear SVM Classifier

&#x20;    ↓

Prediction (Cat / Dog)

```



\---



\## Sample Output



```text

Classification Report



&#x20;             precision    recall  f1-score   support



&#x20;        Cat       0.95      0.94      0.95

&#x20;        Dog       0.94      0.95      0.95



Accuracy: 95%

```



\*(Results may vary depending on dataset size and training samples.)\*



\---



\## Features



\- Cat vs Dog Image Classification

\- HOG Feature Extraction

\- Support Vector Machine (SVM)

\- Image Preprocessing

\- Model Evaluation

\- Prediction on New Images



\---



\## Installation



Install required libraries:



```bash

pip install numpy

pip install opencv-python

pip install scikit-image

pip install scikit-learn

pip install matplotlib

pip install tqdm

```



Or:



```bash

pip install numpy opencv-python scikit-image scikit-learn matplotlib tqdm

```



\---



\## How to Run



1\. Clone the repository:



```bash

git clone <repository-url>

```



2\. Place the dataset inside the project folder:



```text

PetImages/

├── Cat/

└── Dog/

```



3\. Open the notebook:



```bash

jupyter notebook Task3.ipynb

```



4\. Run all cells.



\---



\## Applications



\- Animal Recognition Systems

\- Computer Vision Projects

\- Image Classification Tasks

\- Machine Learning Learning Projects



\---



\## Future Improvements



\- Use CNNs for higher accuracy.

\- Train on larger image sizes.

\- Implement real-time image prediction.

\- Deploy as a web application.



\---



\## Results



\- Successfully classified cat and dog images using SVM.

\- Applied HOG feature extraction for image representation.

\- Achieved effective binary image classification performance.



\---



\## Acknowledgements



\- SkillCraft Technology

\- Kaggle Dogs vs Cats Dataset

\- Scikit-Learn Documentation

\- OpenCV Community



\---



\## SkillCraft Technology Internship



\### Task 3: Support Vector Machine (SVM) for Cat vs Dog Image Classification



This project demonstrates the application of Machine Learning and Computer Vision techniques for image classification using Support Vector Machines.

