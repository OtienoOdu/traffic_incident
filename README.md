# Traffic Incident — Dataset & YOLOv5 Toolkit

A compact toolkit for preparing datasets, annotating images, and training YOLOv5-based object detectors to recognize traffic incidents, obstructions, and vulnerable-road-user collisions.

## What this repo contains

- `annotate.py` — interactive annotation helper for producing YOLO-style bounding-box labels.
- `auto_label.py` — automated/semi-automated labeling utilities (e.g., heuristic or model-assisted pre-labeling).
- `app.py` — minimal demo app for running inference or previewing dataset images and labels.
- `Traffic.py` — project-specific utilities and data structures.
- `yolov5s.pt` — example YOLOv5 weights to bootstrap training or inference.
- `annotations/labels/` — example YOLO-format `.txt` label files.
- `raw_dataset/` — raw images sorted by category (Accidents, Emergency vehicle related, Pedestrian_and_Cyclist, Road_Obstructions, ...).
- `traffic_dataset/` — YOLO-style dataset with `data.yaml` and `train/` and `val/` splits.
- `yolov5/` — included YOLOv5 training and inference scripts and utilities (forked copy).

## Features

- Annotation helpers for creating and editing YOLO-format label files.
- Scripts for automated/semi-automated labeling.
- Dataset layout ready for YOLOv5 training (data.yaml, train/val splits).
- Training and inference via the included `yolov5` scripts.
- Example model weights (`yolov5s.pt`) to get started.

## Quick start

1. Create a Python virtual environment and install dependencies. This repository relies on the `yolov5` requirements (PyTorch, torchvision, and common Python packages). Example using pip:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r yolov5/requirements.txt
```

2. Prepare dataset labels

- Place labeled images and `.txt` labels under `traffic_dataset/train` and `traffic_dataset/val`.
- Inspect `annotations/labels/` for example label formats (YOLO: class x_center y_center width height normalized).

3. Train a model (example)

```powershell
# from repository root
python yolov5/train.py --img 640 --batch 16 --epochs 50 --data traffic_dataset/data.yaml --weights yolov5s.pt
```

4. Run inference

```powershell
python yolov5/detect.py --weights runs/train/exp/weights/best.pt --source raw_dataset/Accidents_and_Collisions/1200px-Multi_vehicle_accident_-_M4_Motorway,_Sydney,_NSW_(8076208846).jpg
```

Or use the minimal `app.py` for quick experiments:

```powershell
python app.py
```

## Tips and troubleshooting

- If training fails due to missing CUDA or PyTorch version mismatches, install a compatible PyTorch build for your GPU or use CPU-only mode.
- Validate label files with a small script to ensure each `.txt` has the correct number of fields and normalized coordinates.
- Keep backups of `raw_dataset/` and `annotations/labels/` before large automated relabeling runs.

## Contributing

Contributions welcome. Please open issues for bugs and feature requests. If you add modules or change dataset formats, update `data.yaml` and provide a short note in the README.

## License

Add a license file if you plan to share publicly (e.g., MIT). This repo currently doesn't include an explicit license.

---

If you'd like, I can: add a CI workflow for training/tests, implement a data-splitting helper script, or push this repository to `https://github.com/OtienoOdu/traffic_incident` (you'll need to provide credentials or run git push locally).
