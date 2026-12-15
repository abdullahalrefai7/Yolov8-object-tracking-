# YOLOv8 Object Detection and Tracking

## Project Description
This project uses YOLOv8 and OpenCV to perform object detection and tracking on video files.

The YOLOv8 model detects objects in each video frame and tracks them across consecutive frames using persistent tracking IDs.

## Technologies Used
- Python
- Ultralytics YOLOv8
- OpenCV

## Installation

Install the required libraries:

```bash
pip install ultralytics opencv-python
```

## Project Structure

```text
YOLOv8-Object-Tracking/
│
├── main.py
├── yolov8n.pt
├── test.mp4
└── README.md
```

## How It Works

1. Import YOLO from Ultralytics and OpenCV.
2. Load the pretrained YOLOv8 Nano model.
3. Load the input video using OpenCV.
4. Read the video frame by frame.
5. Detect and track objects using `model.track()`.
6. Use `persist=True` to maintain tracking information between frames.
7. Draw bounding boxes, class labels, and tracking IDs.
8. Display the processed video.

## Run the Project

```bash
python main.py
```

Press `q` to exit the video window.

## Model

The project uses the pretrained YOLOv8 Nano model (`yolov8n.pt`).

## References
- [Ultralytics YOLO Documentation](https://docs.ultralytics.com/)
- [OpenCV Documentation](https://docs.opencv.org/)
## Demo

Watch the project in action:

https://github.com/abdullahalrefai7/Yolov8-object-tracking-/raw/refs/heads/main/assets/demo.mp4
