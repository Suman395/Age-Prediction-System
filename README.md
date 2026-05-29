# AI Age Prediction System

A Flask-based web app that uses OpenCV DNN models to detect faces from a webcam stream and predict age range and gender in real time.

## Features

- Live webcam video streaming using Flask
- Face detection with OpenCV DNN
- Age range and gender prediction per detected face
- Browser interface with annotated video stream

## Requirements

- Python 3.8+
- `opencv-python`
- `flask`

## Setup

1. Clone or download the repository.
2. Install dependencies:

```bash
pip install flask opencv-python
```

3. Place the pretrained model files in a `models/` directory alongside `age-prediction-system.py`.

The app expects these files:

- `opencv_face_detector.pbtxt`
- `opencv_face_detector_uint8.pb`
- `age_deploy.prototxt`
- `age_net.caffemodel`
- `gender_deploy.prototxt`
- `gender_net.caffemodel`

## Run

```bash
python age-prediction-system.py
```

Then open `http://127.0.0.1:5000` in your browser.

## Files

- `age-prediction-system.py` — main Flask app and detection logic
- `templates/index.html` — UI for live video streaming
- `flowchart.mermaid` — project flowchart

## Notes

- The app uses a webcam feed, so camera permission is required.
- Model files are not included in the repository and must be added separately.
