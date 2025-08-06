# Drowsiness Detection with YOLOv5

## Introduction

This project implements a Drowsiness Detection system using the YOLOv5 object detection framework. It leverages state-of-the-art deep learning models to detect signs of drowsiness in real-time from webcam or video input. The project is based on the [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5) repository and includes a step-by-step tutorial notebook for easy experimentation and customization.

## Features

- Real-time drowsiness detection using webcam or video files
- Easy-to-follow tutorial notebook for setup and experimentation
- Based on the robust and flexible YOLOv5 framework
- Custom training and inference scripts
- Can be integrated into vehicles to help avoid accidents by detecting driver drowsiness

## Directory Structure

```
├── Drowsiness Detection Tutorial.ipynb   # Step-by-step notebook for drowsiness detection
├── yolov5/                              # YOLOv5 submodule (core detection code)
│   ├── detect.py                        # Inference script
│   ├── train.py                         # Training script
│   ├── requirements.txt                 # Python dependencies
│   └── ...                              # Other YOLOv5 files and directories
```

## Installation

1. **Clone this repository** (if not already done):
   ```bash
   git clone <your-repo-url>
   cd yolo_dd
   ```
2. **Install dependencies** (Python >=3.8, PyTorch >=1.8 recommended):
   ```bash
   cd yolov5
   pip install -r requirements.txt
   ```

## Usage

### 1. Run the Tutorial Notebook

Open `Drowsiness Detection Tutorial.ipynb` in Jupyter or VSCode to follow the step-by-step guide for setting up and running drowsiness detection.

### 2. Inference with YOLOv5

You can use the provided YOLOv5 scripts for detection and training:

- **Detect objects (including drowsiness) in images, video, or webcam:**

  ```bash
  python yolov5/detect.py --weights yolov5s.pt --source 0           # Webcam
  python yolov5/detect.py --weights yolov5s.pt --source img.jpg     # Image
  python yolov5/detect.py --weights yolov5s.pt --source vid.mp4     # Video
  ```

- **Train a custom model:**
  ```bash
  python yolov5/train.py --data <data.yaml> --weights '' --cfg yolov5s.yaml --epochs 100
  ```
  See the YOLOv5 documentation for details on preparing your dataset and configuration files.
