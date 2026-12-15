# YOLOv8 Object Tracking

**GitHub Repository:** [Yolov8-object-tracking-](https://github.com/user-attachments/assets/b3f998b9-9316-4677-902c-aed1d6d846ba)

## Project Description

This project uses YOLOv8 and OpenCV to perform object detection and tracking on video files.

The model detects objects in each video frame and tracks them across consecutive frames using persistent tracking IDs.

## Technologies Used

- Python
- Ultralytics YOLOv8
- OpenCV

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Project Structure

```text
Yolov8-object-tracking-/
│
├── main.py
├── tracking_demo.mp4
├── requirements.txt
├── .gitignore
└── README.md
```

## How It Works

1. Load the pretrained YOLOv8 Nano model.
2. Load the input video using OpenCV.
3. Read the video frame by frame.
4. Detect and track objects using `model.track()`.
5. Use `persist=True` to maintain tracking information between frames.
6. Draw bounding boxes, class labels, and tracking IDs.
7. Display the processed video.

## Prediction Demo

Watch the object detection and tracking results:

https://github.com/user-attachments/assets/b3f998b9-9316-4677-902c-aed1d6d846ba

## Model

The project uses the pretrained YOLOv8 Nano model (`yolov8n.pt`).

Ultralytics automatically downloads the model weights if they are not available locally.

## Run the Project

```bash
python main.py
```

Press `q` to exit the video window.

## Requirements

- Python 3.8+
- Ultralytics
- OpenCV

## References

- [Ultralytics YOLO Documentation](https://docs.ultralytics.com/)
- [OpenCV Documentation](https://docs.opencv.org/)
