# 🚗 Self-Driving Car Perception System using Deep Learning & Computer Vision

An end-to-end **Computer Vision** project that simulates the perception pipeline of an autonomous vehicle by integrating **Road & Object Detection**, **Lane Segmentation**, and **Steering Angle Prediction** into a unified pipeline.

This project was developed as the final project for the **Deep Learning with Computer Vision** course taught by **Balaji Chippada (CampusX)**. It demonstrates how multiple deep learning models collaborate to perceive road environments and assist autonomous driving decisions.

---

# 🎥 Demo

## LinkedIn Project Demo

https://www.linkedin.com/feed/update/urn:li:activity:7273640023046967296/

---

# 📌 Project Overview

Autonomous vehicles rely on multiple Computer Vision models instead of a single neural network. Each model performs a specialized perception task that contributes to safe navigation.

This project consists of three independent deep learning modules:

- 🚘 Road & Object Detection using **YOLOv11**
- 🛣️ Lane Segmentation using **YOLOv11 Segmentation**
- 🎯 Steering Angle Prediction using a **Custom CNN (Keras)**

Together, these modules form a simplified autonomous driving perception pipeline.

---

# 🏗️ System Architecture

```
                 Input Road Image / Video
                           │
                           ▼
             ┌─────────────────────────┐
             │  YOLOv11 Object Detection │
             └─────────────────────────┘
                           │
                           ▼
        Detect Vehicles, Pedestrians, Traffic Signs

                           │
                           ▼
          ┌──────────────────────────────┐
          │ YOLOv11 Lane Segmentation     │
          └──────────────────────────────┘
                           │
                           ▼
                Generate Lane Masks

                           │
                           ▼
          ┌──────────────────────────┐
          │ Steering Prediction CNN  │
          └──────────────────────────┘
                           │
                           ▼
                Predicted Steering Angle
```

---

# ✨ Features

- Real-time road and object detection
- Lane segmentation for road understanding
- Steering angle prediction using CNN
- Modular deep learning architecture
- Image and video inference
- Easily extensible project structure
- End-to-end autonomous driving perception workflow

---

# 🧠 Models Used

## 1. Road & Object Detection

**Model:** YOLOv11

### Purpose

Detects important road objects such as:

- Cars
- Trucks
- Buses
- Motorcycles
- Pedestrians
- Traffic Signs
- Traffic Signals

### Output

- Bounding Boxes
- Class Labels
- Confidence Scores

---

## 2. Lane Segmentation

**Model:** YOLOv11 Segmentation

### Purpose

Segments lane markings to identify the drivable area and lane boundaries.

### Output

- Lane Masks
- Lane Boundaries
- Driving Path

---

## 3. Steering Angle Prediction

**Model:** Custom CNN (TensorFlow/Keras)

### Purpose

Predicts the steering angle directly from front-facing road images.

### Output

- Steering Angle (Degrees)

---

# 📂 Dataset

Instead of relying on a single dataset, multiple publicly available datasets were collected, merged, cleaned, and reorganized.

The preprocessing pipeline included:

- Dataset merging
- Image resizing
- Label normalization
- Annotation verification
- Duplicate removal
- Directory restructuring

Separate datasets were prepared for:

- Object Detection
- Lane Segmentation
- Steering Angle Prediction

---

# 🛠️ Tech Stack

- Python
- OpenCV
- NumPy
- TensorFlow / Keras
- PyTorch
- YOLOv11
- Ultralytics
- Matplotlib
- Jupyter Notebook

---

# 📁 Project Structure

```
Self-Drive-Car-Computer-Vision/

│── app/
│   ├── road_detection/
│   ├── lane_segmentation/
│   ├── steering_angle_prediction/
│   └── app.py
│
│── assets/
│   ├── record.mp4
│   ├── record1.mp4
│   ├── record2.mp4
│   ├── record3.mp4
│   ├── thumbnail1.jpeg
│   ├── thumbnail2.jpg
│   ├── v1.mp4
│   ├── v2.mp4
│   └── v3.mp4
│
│── miscellaneous/
│── requirements.txt
│── README.md
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/Divyayadav45/Self_Driving_Car.git

cd Self_Driving_Car
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

Launch the Streamlit application

```bash
streamlit run app/app.py
```

---

# 📊 Results

The project successfully demonstrates three important perception capabilities required for autonomous driving:

- ✅ Road & Object Detection
- ✅ Lane Segmentation
- ✅ Steering Angle Prediction

Each module can be executed independently or integrated into a complete perception pipeline.

---

# 📸 Project Preview

Demo videos are available inside the **assets/** directory.

- record.mp4
- record1.mp4
- record2.mp4
- record3.mp4

---

# 📚 Kaggle Notebooks

The individual models were developed and trained using Kaggle notebooks.

- Steering Angle Prediction
- YOLOv11 Road Lane Segmentation
- YOLOv11 Object Detection

---

# 🔮 Future Improvements

- Traffic Sign Recognition
- Traffic Light State Detection
- Object Tracking (DeepSORT)
- Distance Estimation
- Semantic Segmentation
- Bird's-Eye View Transformation
- Vision Transformers
- Real-Time Edge Deployment

---

# 📖 Learning Outcomes

Through this project, I gained hands-on experience with:

- Deep Learning
- Computer Vision
- Object Detection
- Image Segmentation
- CNN Regression
- YOLOv11 Training
- Autonomous Driving Perception
- Dataset Engineering
- End-to-End AI Pipeline Design

---

# 👩‍💻 Author

**Divya Yadav**

- LinkedIn: https://www.linkedin.com/in/divyayadav-ai
- GitHub: https://github.com/Divyayadav45

---

# ⭐ Acknowledgements

This project was completed as the capstone project for the **Deep Learning with Computer Vision** course by **Balaji Chippada (CampusX)**. It combines modern computer vision techniques to simulate the perception pipeline of an autonomous vehicle and strengthen practical understanding of AI-powered driving systems.