# Hard Hat Detection with YOLO

This is a beginner-friendly project where I trained a YOLO model to detect workers wearing helmets (hard hats) in images. The project was done using Google Colab and Ultralytics YOLO.

## Project Goal
- Detect workers wearing helmets
- Detect workers without helmets
- Optional: detect just the head location

## Dataset
- I used the [Hard Hat Detection Dataset](https://www.kaggle.com/datasets/andrewmvd/hard-hat-detection)
- The dataset has annotations in XML format (Pascal VOC)
- I converted the annotations to YOLO format using a Python script


## How to use
1. Download the dataset from Kaggle.
2. Convert the annotations using `hardhat_detection_yolo.ipynb`.
3. Train a YOLO model (optional) using:

```bash
!yolo detect train data=data.yaml model=yolov8s.pt epochs=20 imgsz=640
