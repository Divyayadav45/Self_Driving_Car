# 🚗 Self-Driving Car Perception System using Deep Learning & Computer Vision

An end-to-end **Computer Vision** project that simulates the perception pipeline of an autonomous vehicle by combining **Object Detection**, **Lane Segmentation**, and **Steering Angle Prediction** into a unified system.

This project was developed as the final project for the **Deep Learning with Computer Vision** course, with the goal of understanding how multiple deep learning models collaborate to perceive and navigate a driving environment.

---

# 📌 Project Overview

Autonomous vehicles rely on multiple Computer Vision models rather than a single neural network. Each model solves a different perception task that contributes to safe navigation.

This project implements three independent deep learning modules:

* 🚘 **Road & Object Detection** using **YOLOv11**
* 🛣️ **Lane Segmentation** using **YOLOv11**
* 🎯 **Steering Angle Prediction** using a custom CNN model

Together, these modules form a simplified perception pipeline for self-driving vehicles.

---

# 🏗️ System Architecture

```
Input Road Image / Video
            │
            ▼
 ┌───────────────────────┐
 │  YOLOv11 Object Detector │
 └───────────────────────┘
            │
            ▼
 Detect Vehicles, Pedestrians,
 Traffic Signs & Road Objects

            │
            ▼
 ┌───────────────────────┐
 │ YOLOv11 Lane Segmentation │
 └───────────────────────┘
            │
            ▼
 Generate Lane Masks

            │
            ▼
 ┌───────────────────────┐
 │ Steering Prediction CNN │
 └───────────────────────┘
            │
            ▼
 Predicted Steering Angle
```

---

# 🚀 Features

* Real-time object detection using YOLOv11
* Lane segmentation for autonomous navigation
* Steering angle prediction using a custom deep learning model
* Modular architecture for independent model development
* Image and video inference support
* Easy-to-extend project structure

---

# 🧠 Models Used

## 1️⃣ Road & Object Detection

**Model:** YOLOv11

### Purpose

Detects important road objects including:

* Cars
* Trucks
* Buses
* Pedestrians
* Motorcycles
* Traffic Signals
* Road Infrastructure

### Output

* Bounding Boxes
* Class Labels
* Confidence Scores

---

## 2️⃣ Lane Segmentation

**Model:** YOLOv11 Segmentation

### Purpose

Segments lane markings to identify the drivable path.

Unlike object detection, segmentation predicts a mask for every lane pixel, enabling more accurate road understanding.

### Output

* Lane Masks
* Road Boundaries
* Driving Path

---

## 3️⃣ Steering Angle Prediction

**Model:** Custom CNN (Keras)

### Purpose

Predicts the steering angle directly from road images.

The model learns the relationship between the visual scene and the steering command, enabling end-to-end driving behavior.

### Output

Predicted Steering Angle (Degrees)

---

# 📂 Dataset Preparation

Finding a single dataset covering all required tasks proved challenging.

Instead of relying on one dataset, multiple publicly available datasets were collected, merged, cleaned, and reorganized.

The preprocessing pipeline included:

* Dataset merging
* Image resizing
* Label normalization
* Annotation validation
* Duplicate removal
* Directory restructuring

Two custom datasets were ultimately created:

* Object Detection Dataset
* Lane Segmentation Dataset

---

# 🛠️ Technologies Used

* Python
* PyTorch
* TensorFlow / Keras
* OpenCV
* YOLOv11
* NumPy
* Matplotlib
* Ultralytics
* Jupyter Notebook

---

# 📁 Project Structure

```
Self-Driving-Car/
│
├── datasets/
│
├── object_detection/
│
├── lane_segmentation/
│
├── steering_prediction/
│
├── models/
│
├── notebooks/
│
├── outputs/
│
├── utils/
│
├── requirements.txt
│
└── README.md
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/Self-Driving-Car.git

cd Self-Driving-Car
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

### Object Detection

```bash
python object_detection/inference.py
```

### Lane Segmentation

```bash
python lane_segmentation/inference.py
```

### Steering Prediction

```bash
python steering_prediction/predict.py
```

---

# 📊 Results

The project successfully demonstrates three essential perception capabilities required in autonomous driving:

✅ Object Detection

✅ Lane Segmentation

✅ Steering Angle Prediction

Each module can be executed independently or integrated into a complete perception pipeline.

---

# 🔮 Future Improvements

* Traffic Sign Recognition
* Traffic Light State Detection
* Distance Estimation
* Object Tracking (Deep SORT)
* Sensor Fusion (Camera + LiDAR)
* Bird's-Eye View Transformation
* Semantic Segmentation
* Vision Transformer-based Perception
* Real-time Deployment on Edge Devices

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

* Object Detection
* Image Segmentation
* Deep Learning
* Autonomous Driving Perception
* Computer Vision Pipelines
* Dataset Engineering
* YOLOv11 Training
* CNN-based Regression
* Model Evaluation
* End-to-End AI System Design

---

# ⭐ Acknowledgements

This project was developed as part of my learning journey in **Deep Learning and Computer Vision**. It combines concepts from modern autonomous driving research with practical implementation to better understand how perception systems are designed in self-driving vehicles.
