# Driver Drowsiness Detection System using CNN and OpenCV

## Project Overview
Driver drowsiness is one of the leading causes of road accidents. This project implements a real-time driver drowsiness detection system using Convolutional Neural Networks (CNN) and computer vision techniques. The system continuously monitors the driver’s eye state through a webcam and triggers an alarm when prolonged eye closure is detected.

---

## Objectives
- Detect driver eye states (Open / Closed) in real time
- Identify drowsiness using eye aspect behavior
- Alert the driver using an alarm sound
- Reduce accident risk caused by fatigue

---

## Technologies Used

### Programming Language
- Python

### Deep Learning
- CNN
- Keras
- TensorFlow

### Computer Vision
- OpenCV

### Face & Eye Detection
- Haar Cascade Classifiers

### Audio Alert
- WAV alarm sound

### Development Tool
- VS Code

---

## Project Structure

```bash
Driver-drowsiness-detection-CNN-keras-OpenCV/
│
├── haarcascade/               # Haar cascade XML files for face & eye detection
├── alarm/                     # Alarm sound files
├── Train_model.py             # Script to train CNN model
├── detection.py               # Real-time drowsiness detection script
├── CNN_model.h5               # Trained CNN model
├── CNN.h5                     # Alternative trained model
├── README.md                  # Project documentation
├── .gitignore                 # Git ignored files
└── .vscode/                   # VS Code configuration
```

---

## How the System Works

1. **Face Detection**  
   Webcam captures live video and detects the driver’s face.

2. **Eye Detection**  
   Haar Cascade classifiers locate eyes within the detected face.

3. **CNN Classification**  
   CNN model classifies eyes as Open or Closed.

4. **Drowsiness Logic**  
   Continuous eye closure increases a drowsiness score.

5. **Alert System**  
   Alarm is triggered when the score exceeds a threshold.

---

## CNN Model Description

### Input
- Grayscale eye images

### Layers
- Convolutional layers for feature extraction
- MaxPooling layers for dimensionality reduction
- Fully Connected layers for classification

### Output
- `0 → Eyes Closed`
- `1 → Eyes Open`

---

## Installation and Setup

### 1. Install Dependencies

```bash
pip install tensorflow keras opencv-python numpy playsound
```

### 2. Train the Model (Optional)

```bash
python Train_model.py
```

### 3. Run Drowsiness Detection

```bash
python detection.py
```

> Ensure your webcam is connected before running the detection script.

---

## Dataset
- Eye images categorized into Open and Closed states
- Dataset used to train CNN for accurate classification
- Dataset not included in the repository

---

## Results
- Accurate real-time eye state detection
- Effective drowsiness alert system
- Works under normal lighting conditions

---

## Applications
- Driver safety systems
- Advanced Driver Assistance Systems (ADAS)
- Fleet monitoring
- Smart vehicles

---

## Future Enhancements
- Head pose estimation
- Yawn detection
- Mobile application integration
- Improved accuracy using transfer learning

---

## Author
**Ruthvika Reddy**  
Assignment Project – Driver Drowsiness Detection

---

## License
This project is for educational and academic purposes only.
