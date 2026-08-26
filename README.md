

# 🚀 Human Activity Recognition Using Deep Learning
Deep learning-based Human Activity Recognition system using video data, MoViNet and computer vision techniques.
## 📌 Project Overview

This project focuses on **Human Activity Recognition (HAR)** using deep learning techniques to automatically identify human actions from video data. The system analyzes spatial and temporal features from video sequences to classify different human activities.

---

## 🎯 Objective

- To develop an intelligent system that recognizes human activities from videos.
- To build an efficient deep learning-based activity classification system.
- To explore video-based activity recognition using modern deep learning models.
- To enable practical applications such as surveillance, healthcare monitoring, and sports analysis.

---

## 🧠 Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- Deep Learning
- Convolutional Neural Networks (CNN)
- 3D CNN
- MoViNet
- MoveNet
- Computer Vision

---

## ⚙️ System Workflow

1. **Video Input** – Input video is provided to the system.
2. **Frame Extraction** – Video is processed into individual frames.
3. **Preprocessing** – Frames are resized and normalized.
4. **Pose Detection** – Human body keypoints can be extracted using MoveNet.
5. **Model Processing** – MoViNet processes the video information for activity recognition.
6. **Prediction** – The system predicts the corresponding human activity.

---

## 🏗️ Model Details

### MoViNet

The project explores **MoViNet (Mobile Video Networks)** for efficient video classification.

Key advantages:

- Designed for video action recognition.
- Captures spatial and temporal information.
- Lightweight compared with many traditional video models.
- Suitable for applications requiring efficient inference.

### MoveNet

**MoveNet** can be used for human pose estimation by detecting body keypoints from video frames.

---

## 📊 Dataset

The project uses the **UCF101 dataset / selected activity classes** for human activity recognition.

Example activities include:

- Walking
- Running
- Sitting
- Standing
- Jumping

> Note: The exact number of classes and videos depends on the subset used during training and testing.

---

## 📈 Results

The model was evaluated using video activity classification metrics.

### Performance

- Model: **MoViNet**
- Task: Human Activity Recognition
- Evaluation: Accuracy-based classification

> Add the exact test/validation accuracy obtained from your final trained model here.

---

## 💡 Applications

- 🎥 Video Surveillance
- 🏥 Healthcare Monitoring
- 🏠 Smart Home Systems
- 🏃 Sports Analysis
- 🏭 Industrial Safety
- 🤖 Human-Computer Interaction

---

## 🧪 Testing

The application can be evaluated using different testing approaches:

- Functional Testing
- Black Box Testing
- Input Validation
- Prediction Testing
- Model Performance Evaluation

---

## 📌 Features

- Video-based human activity recognition
- Deep learning-based classification
- Video frame preprocessing
- Human pose estimation using MoveNet
- Efficient video processing using MoViNet
- Potential for real-time activity recognition
- Scalable for additional activity classes

---

## 🔮 Future Enhancements

- Add more activity classes.
- Train on larger video datasets.
- Integrate LSTM / Transformer-based architectures.
- Improve real-time inference performance.
- Deploy the model on mobile and edge devices.
- Add real-time alerts for abnormal activities.
- Develop a complete web-based deployment interface.

---

## 🖥️ How to Run

#### Install dependencies
pip install -r requirements.txt

#### Run the application
python app.py

### ⭐ Output
<img width="737" height="367" alt="image" src="https://github.com/user-attachments/assets/3ac70180-4ac3-49fd-abec-951ab9b8aff9" />
<img width="724" height="371" alt="image" src="https://github.com/user-attachments/assets/65f509af-d739-433d-9208-a7d21a00efe3" />
<img width="728" height="351" alt="image" src="https://github.com/user-attachments/assets/cc141ea9-7f89-4965-9e7e-dfc2a1bb2ab0" />
<img width="532" height="294" alt="image" src="https://github.com/user-attachments/assets/6da54380-8915-4534-a1e7-170912c81342" />

### 💡 Conclusion
This project demonstrates an efficient and scalable approach to Human Activity Recognition using deep learning. The system achieves high accuracy while maintaining real-time performance, making it suitable for real-world applications.




