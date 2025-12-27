# AI Based Animal Recognition and Repellent System

This project uses YOLO and TensorFlow Lite models to detect and classify animals in real-time from a webcam feed. It triggers an alert when dangerous animals are detected.

[![Project Image](https://s3.theicore.org/projects/projects/cf333668-1a84-4827-a883-f85f42202664/images/1766415589432_1000346985.webp.webp)](https://theicore.org/projects/view/cf333668-1a84-4827-a883-f85f42202664)

## Prerequisites

- Python 3.8 or higher
- Webcam
- Windows OS (for audio alerts)

## Setup Instructions

### 1. Create Virtual Environment

Open PowerShell in the project directory and run:

```powershell
python -m venv venv
```

### 2. Activate Virtual Environment

```powershell
.\venv\Scripts\Activate.ps1
```

If you encounter an execution policy error, run:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then try activating again.

### 3. Install Dependencies

```powershell
pip install opencv-python
pip install ultralytics
pip install tensorflow
pip install numpy
```

**Alternative:** Install all at once:

```powershell
pip install opencv-python ultralytics tensorflow numpy
```

## Project Files

- `detect_script2.py` - Main detection script
- `yolov8n.pt` - YOLO model weights
- `object_identifier_model.tflite` - Custom TensorFlow Lite model for animal classification
- `class_indices.json` - Class labels mapping
- `detections.csv` - Log file for dangerous animal detections (generated automatically)

## Running the Script

1. Make sure your virtual environment is activated
2. Run the detection script:

```powershell
python detect_script2.py
```

3. The webcam feed will open in a new window
4. Press `q` to quit the application

## Features

- Real-time object detection using YOLOv8
- Custom animal classification using TensorFlow Lite
- Audio alerts for dangerous animals (classes ending with `_dang`)
- Detection logging to CSV file with timestamps
- Color-coded bounding boxes:
  - **Green**: Custom classified objects
  - **Blue**: Common YOLO detections

## Troubleshooting

### Webcam not opening
- Check if another application is using the webcam
- Try changing the camera index in the script: `cap = cv2.VideoCapture(1)` or `2`

### Model files missing
Ensure these files are in the project directory:
- `yolov8n.pt`
- `object_identifier_model.tflite`
- `class_indices.json`

### Import errors
Make sure the virtual environment is activated and all dependencies are installed.

## Deactivating Virtual Environment

When done, deactivate the virtual environment:

```powershell
deactivate
```
