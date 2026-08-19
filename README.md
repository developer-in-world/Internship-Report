# Industrial Computer Vision & Edge AI

## Technical Project Report — NDA-Safe Public Version

> **Confidentiality Notice**
>
> This document provides a high-level technical overview of computer vision and machine learning work completed during an industry internship. Due to confidentiality and non-disclosure obligations, this report intentionally excludes proprietary datasets, company-specific images, internal systems, production data, confidential business logic, infrastructure details, model artifacts, exact performance results, and other sensitive information.
>
> The purpose of this document is to demonstrate the technical concepts, engineering methodology, tools, and machine learning workflow involved without disclosing confidential information.

---

## 1. Project Overview

This project involved the exploration and development of **computer vision solutions for industrial visual inspection**, with emphasis on dataset preparation, image annotation, deep-learning model development, evaluation, and deployment-oriented experimentation.

The work primarily involved:

- Computer vision
- Image dataset preparation
- Image annotation
- Object detection and segmentation
- YOLO-based deep learning
- Model training and evaluation
- Linux-based ML development
- Edge AI deployment concepts

The project provided practical exposure to the complete lifecycle of a computer vision system, from preparing raw visual data to evaluating trained models and considering their use on edge computing systems.

---

## 2. Problem Context

Visual inspection is an important part of many industrial and manufacturing processes.

Traditional inspection can involve human operators visually examining components or products. Computer vision provides an opportunity to automate or assist parts of this process by allowing machines to analyze images and identify relevant objects or regions.

A generalized computer vision pipeline for such a system can be represented as:

```text
Image Acquisition
       ↓
Dataset Preparation
       ↓
Data Annotation
       ↓
Data Validation
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Inference
       ↓
Deployment / Edge Integration
```

The actual industrial use case, components, datasets, production environment, and internal implementation details are intentionally omitted from this public report.

---

## 3. Objectives

The technical objectives of the work included:

1. Understanding the requirements of an industrial computer vision problem.
2. Preparing image datasets suitable for machine learning.
3. Performing structured annotation of visual data.
4. Exploring object detection and segmentation approaches.
5. Training YOLO-based computer vision models.
6. Evaluating trained models on unseen data.
7. Understanding model inference and deployment considerations.
8. Working within a Linux-based development environment.
9. Exploring the requirements of running computer vision workloads on edge computing systems.

---

## 4. Dataset Preparation

Dataset quality plays a critical role in the performance of computer vision models.

Before training, image data must be reviewed and prepared carefully.

The general workflow followed was:

```text
Raw Images
    ↓
Quality Inspection
    ↓
Remove Unusable Samples
    ↓
Organize Dataset
    ↓
Annotation
    ↓
Dataset Validation
    ↓
Train / Validation / Test Preparation
```

### 4.1 Image Collection

Images were collected for the computer vision workflow.

During collection, factors such as the following can affect dataset quality:

- Camera position
- Object orientation
- Lighting
- Background
- Image sharpness
- Object visibility
- Distance from the camera

Specific image sources, equipment, components, quantities, and acquisition procedures are not included because they relate to confidential project information.

### 4.2 Dataset Cleaning

Raw datasets may contain images that are unsuitable for model training.

Examples include:

- Blurry images
- Incorrectly captured images
- Duplicate or near-duplicate samples
- Images where the target is not sufficiently visible
- Corrupted files
- Incorrectly categorized samples

Filtering such samples helps improve overall dataset quality.

---

## 5. Data Annotation

Supervised computer vision models require labeled examples.

Annotation provides the ground-truth information that the model attempts to learn.

Two important computer vision annotation concepts relevant to the project were:

### Object Detection

Object detection identifies both:

1. **What** an object is.
2. **Where** it is located.

A typical object-detection annotation uses a bounding box:

```text
+-------------------------------+
|                               |
|       +-------------+         |
|       |   Object    |         |
|       |             |         |
|       +-------------+         |
|                               |
+-------------------------------+
```

The model can then predict:

```text
Class
Bounding Box
Confidence Score
```

### Image Segmentation

Segmentation provides more detailed localization.

Instead of placing only a rectangular bounding box around an object, segmentation attempts to identify the pixels belonging to the target region.

Conceptually:

```text
Input Image
     ↓
Segmentation Model
     ↓
Pixel-Level Mask
```

This can be valuable in industrial vision scenarios where understanding the precise shape or region of an object is important.

---

## 6. YOLO-Based Computer Vision

The project involved working with **YOLO-based object detection and segmentation**, including training **YOLOv11 segmentation models**.

YOLO stands for **You Only Look Once**.

YOLO models are widely used for computer vision tasks because they are designed for efficient inference while providing strong object-localization capabilities.

A simplified inference pipeline is:

```text
Input Image
     ↓
YOLO Model
     ↓
Feature Extraction
     ↓
Detection / Segmentation Prediction
     ↓
Confidence Filtering
     ↓
Final Prediction
```

For segmentation, the model additionally predicts masks representing target regions.

---

## 7. Model Training Workflow

The general model-development workflow consisted of multiple stages.

```text
Prepared Dataset
       ↓
Training Data
       ↓
Model
       ↓
Forward Pass
       ↓
Prediction
       ↓
Loss Calculation
       ↓
Backpropagation
       ↓
Weight Update
       ↓
Repeat
```

During training, the model attempts to minimize its prediction error by adjusting its internal parameters.

The exact training configuration, dataset size, hyperparameters, model artifacts, compute infrastructure, and internal experimental results are intentionally excluded.

---

## 8. Training, Validation and Testing

Separating data correctly is important when developing machine learning models.

### Training Set

Used by the model to learn patterns from examples.

```text
Training Images
      ↓
Model
      ↓
Calculate Loss
      ↓
Update Weights
```

### Validation Set

Used during model development to evaluate how well the model generalizes to data that was not directly used for updating its parameters.

Validation results can help identify issues such as overfitting.

### Test / Evaluation Data

Used to evaluate the final model on unseen examples.

This separation helps prevent misleading conclusions based solely on training performance.

---

## 9. Model Evaluation

After training, the model must be evaluated to understand its behavior.

Common metrics relevant to object detection and segmentation include:

### Precision

Precision measures how many predicted positive detections are actually correct.

```text
Precision = TP / (TP + FP)
```

### Recall

Recall measures how many actual target instances were successfully detected.

```text
Recall = TP / (TP + FN)
```

### Intersection over Union (IoU)

IoU measures the overlap between the predicted region and the ground-truth region.

```text
IoU = Area of Intersection / Area of Union
```

Higher IoU indicates better localization.

### Mean Average Precision (mAP)

mAP is commonly used for evaluating object-detection and segmentation models across classes and/or IoU thresholds.

Exact performance measurements from the internship project are not disclosed in this report.

---

## 10. Model Inference

Training and inference are different stages of a machine learning system.

During training:

```text
Image + Ground Truth
        ↓
      Model
        ↓
      Loss
        ↓
Backpropagation
        ↓
Update Parameters
```

During inference:

```text
New Image
    ↓
Trained Model
    ↓
Prediction
```

Inference represents how the trained model is used after the learning process has been completed.

---

## 11. Linux-Based Development

The development workflow involved working in a **Linux-based environment**.

Linux is widely used for machine learning development, servers, embedded systems, and edge computing environments.

Relevant development activities included working with:

- Python environments
- ML dependencies
- Command-line tools
- File and directory management
- Model training and inference workflows
- Ubuntu-based environments

Company-specific infrastructure and deployment configurations are not included.

---

## 12. Edge AI

An important aspect of the project involved exposure to computer vision deployment on **Ubuntu-based edge computing systems**.

Edge computing means processing information close to where the data is generated.

A simplified cloud-based approach might look like:

```text
Camera
   ↓
Network
   ↓
Cloud Server
   ↓
ML Inference
   ↓
Result
```

An edge-oriented approach can instead look like:

```text
Camera
   ↓
Edge Device
   ↓
ML Inference
   ↓
Result
```

Running inference closer to the data source can provide advantages such as:

- Lower latency
- Reduced network dependency
- Reduced bandwidth requirements
- Faster local decision making
- Improved data locality

Actual hardware, network architecture, production infrastructure, optimization parameters, and company-specific deployment mechanisms are intentionally not disclosed.

---

## 13. Engineering Challenges

Industrial computer vision involves challenges beyond simply training a neural network.

General challenges encountered or considered during this type of workflow include:

### Dataset Quality

Poor-quality or inconsistent images can negatively affect model performance.

### Annotation Quality

Incorrect annotations introduce incorrect supervision during training.

### Dataset Variation

Changes in lighting, orientation, positioning, backgrounds, and visual appearance can influence predictions.

### Generalization

A model should perform reliably on unseen examples rather than memorizing its training data.

### Computational Constraints

Models intended for edge environments must consider available:

- Compute resources
- Memory
- Storage
- Inference latency

This creates a practical trade-off between model complexity, accuracy, and inference efficiency.

---

## 14. Technical Skills Applied

### Machine Learning

- Computer Vision
- Deep Learning
- Model Training
- Model Evaluation
- Model Inference

### Computer Vision

- Image Dataset Preparation
- Image Annotation
- Object Detection
- Image Segmentation
- YOLO
- YOLOv11 Segmentation

### Engineering

- Python
- Linux
- Ubuntu
- Dataset Management
- ML Experimentation
- Edge AI concepts

---

## 15. Key Learnings

This project provided practical understanding of how computer vision systems move beyond theoretical model training into real engineering workflows.

Major learnings included:

- Understanding the importance of dataset quality.
- Preparing visual data for machine learning.
- Working with annotated computer vision datasets.
- Understanding the difference between object detection and segmentation.
- Training YOLO-based segmentation models.
- Evaluating computer vision models.
- Understanding the difference between training and inference.
- Working with Linux-based machine learning environments.
- Understanding practical considerations involved in edge AI.
- Recognizing the importance of reproducible and structured ML workflows.

One of the most important lessons was that developing a successful machine learning system involves much more than selecting a model. Dataset quality, annotation quality, evaluation methodology, software engineering, deployment environment, and computational constraints all contribute to the final system.

---

## 16. Technology Overview

| Area | Technologies / Concepts |
|---|---|
| Programming | Python |
| Machine Learning | Deep Learning |
| Computer Vision | Object Detection, Image Segmentation |
| Model Family | YOLO |
| Model Work | YOLOv11 Segmentation |
| Development Environment | Linux, Ubuntu |
| Deployment Area | Edge AI / Edge Computing |
| Data Work | Image Collection, Cleaning, Annotation, Dataset Preparation |
| ML Lifecycle | Training, Validation, Evaluation, Inference |

---

## 17. Confidentiality and NDA

This repository/report is intentionally limited to **non-confidential technical information**.

The following are **not included**:

- Proprietary datasets
- Dataset samples
- Internal company images
- Product/component identities where confidential
- Internal annotation data
- Dataset sizes or distributions where confidential
- Proprietary source code
- Trained model weights
- Internal model configurations
- Confidential hyperparameters
- Exact performance results
- Internal documentation
- Production architecture
- Network or infrastructure information
- Internal tools or platform details
- Business logic
- Manufacturing process details
- Customer information
- Company-specific deployment procedures

Any diagrams included in this document are conceptual illustrations created solely to explain general machine learning and computer vision concepts. They do not represent internal company architecture.

---

## 18. Disclaimer

This document is a personal technical summary intended to demonstrate learning and engineering experience.

It does **not** contain or reproduce proprietary company material, confidential datasets, internal documentation, source code, model artifacts, production configurations, or trade secrets.

The descriptions are intentionally generalized to comply with confidentiality and non-disclosure obligations.

---

## Author

**Gnanendra M**

GitHub:  
https://github.com/developer-in-world

LinkedIn:  
https://www.linkedin.com/in/gnanendralinked
