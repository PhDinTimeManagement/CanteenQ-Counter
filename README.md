# CanteenQ Counter

![Computer Vision: Object Detection and Counting](https://img.shields.io/badge/Computer%20Vision-Object%20Detection%20and%20Counting-brown.svg)

A notebook-based computer vision project for detecting and counting people and ordering kiosks in canteen queue scenes. 

> The repository includes a Roboflow YOLOv8-format dataset, YOLOv8 Nano training and tuning artifacts, sample test images, demo media, and an exploratory DeepLabV3+ segmentation workflow.

## Authors

[Chloe Xin DAI<sup>*</sup>](https://github.com/PhDinTimeManagement) <br>
[Albert You Kang WANG<sup>*</sup>](https://github.com/Albertwyk) <br>
Joshua Ho Yin LAM<sup>*</sup> <br>

<sup>*</sup> These authors contributed equally to this work.

## Project Demo

Note: The demo is high-resolution and may take a few moments to load.

### YOLOv8 Object Detection and Counting

The YOLOv8 workflow detects `Human` and `orderKiosk` objects, draws bounding boxes, counts each class, and overlays a simple queue waiting-time estimate.

<p align="center">
  <img src="media/YOLOv8_VSQ.gif" width="640" alt="YOLOv8 object detection demo">
</p>

### DeepLabV3+ Segmentation Experiment

The segmentation workflow runs a DeepLabV3+ model and applies OpenCV post-processing to estimate people counts from the segmentation output.

<p align="center">
  <img src="media/Segmentation_VSQ.gif" width="640" alt="DeepLabV3+ segmentation demo">
</p>

## Features

- **YOLOv8 object detection** for two classes: `Human` and `orderKiosk`.
- **Image inference** on sample canteen images in `Test_Image_Folder/`.
- **Video-frame counting workflow** that counts humans and ordering kiosks, draws bounding boxes, and overlays queue statistics.
- **Waiting-time heuristic** from the notebook:

  ```text
  average_wait_time_minutes = number_of_humans * 0.6 / number_of_ordering_kiosks
  ```

- **Hyperparameter tuning artifacts** from a 100-iteration Ultralytics tuning run.
- **Training artifacts** including checkpoints, metrics CSV files, plots, confusion matrices, and validation predictions.
- **Segmentation baseline / experiment** using the external `DeepLabV3Plus-Pytorch` implementation with OpenCV contour-based post-processing.

## Tech Stack

| Area | Tools / libraries |
| --- | --- |
| Object detection | Ultralytics YOLOv8, `yolov8n.pt` |
| Dataset management | Roboflow YOLOv8 export |
| Notebook environment | Python 3.11 notebook metadata, Jupyter/IPython |
| Image and video processing | OpenCV, NumPy, Pillow, Matplotlib |
| Segmentation experiment | DeepLabV3+ via `VainF/DeepLabV3Plus-Pytorch` |
| Model artifacts | PyTorch `.pt` checkpoints |

## Repository Structure

```text
CanteenQ Counter
├── CanteenQ-Counter-7/                         # Roboflow YOLOv8 dataset export, version 7
│   ├── data.yaml                               # Dataset class names and split paths
│   ├── README.dataset.txt                      # Roboflow dataset metadata
│   ├── README.roboflow.txt                     # Roboflow export notes
│   ├── train/images, train/labels              # Training split
│   ├── valid/images, valid/labels              # Validation split
│   └── test/images, test/labels                # Test split
├── Object-Detection-and-Counting-System-Cleaned.ipynb
│                                               # Main notebook: dataset import, segmentation, tuning, training, inference
├── Test_Image_Folder/                          # Six full-resolution sample images for manual inference
├── media/                                      # Demo GIF and MP4 files
├── train103/                                   # 100-epoch YOLOv8 training run artifacts
│   ├── args.yaml
│   ├── results.csv
│   ├── results.png
│   ├── confusion_matrix*.png
│   └── weights/best.pt, weights/last.pt
├── train42/                                    # Tuning-related 10-epoch run artifacts
├── tune/                                       # Hyperparameter tuning results and best hyperparameters
├── yolov8n.pt                                  # Base YOLOv8 Nano checkpoint used by the notebook
├── LICENSE
└── README.md
```

## Dataset

The included dataset is `CanteenQ Counter - v7 CanteenQ_Dataset_V7`, exported from Roboflow on **2024-05-03** in YOLOv8 format.

| Split | Images | Label files |
| --- | ---: | ---: |
| Train | 1,260 | 1,260 |
| Validation | 120 | 120 |
| Test | 60 | 60 |
| **Total** | **1,440** | **1,440** |

Class definitions are stored in `CanteenQ-Counter-7/data.yaml`:

| Class ID | Class name | Annotated instances |
| ---: | --- | ---: |
| 0 | `Human` | 7,002 |
| 1 | `orderKiosk` | 7,577 |
| **Total** |  | **14,579** |

Dataset notes from the Roboflow export:

- Images are resized to **640 × 640** using stretch resizing.
- EXIF orientation is stripped during preprocessing.
- Augmentation includes random rotation, Gaussian blur, and salt-and-pepper noise.

## Model Artifacts and Reported Results

The repository includes trained YOLOv8 checkpoints and run outputs. The main completed training run appears to be `train103/`, which was trained for 100 epochs using the tuned hyperparameters in `tune/best_hyperparameters.yaml` and `train103/args.yaml`.

| Artifact | Purpose |
| --- | --- |
| `yolov8n.pt` | Base YOLOv8 Nano checkpoint used to initialize training and tuning. |
| `tune/best_hyperparameters.yaml` | Best hyperparameters from a 100-iteration tuning run. |
| `train42/weights/best.pt` | Best model from the 10-epoch tuning-related run referenced by the tuning output. |
| `train103/weights/best.pt` | Best checkpoint from the 100-epoch training run. |
| `train103/weights/last.pt` | Last checkpoint from the 100-epoch training run. |
| `train103/results.csv` | Per-epoch training and validation metrics. |
| `train103/results.png` | Training curves for losses, precision, recall, mAP50, and mAP50-95. |

Reported validation metrics from `train103/results.csv`:

| Metric | Value |
| --- | ---: |
| Final precision | 0.98238 |
| Final recall | 0.97870 |
| Final mAP50 | 0.98784 |
| Final mAP50-95 | 0.73448 |
| Best mAP50 in run | 0.99033 at epoch 52 |
| Best mAP50-95 in run | 0.74164 at epoch 85 |

The tuning summary in `tune/best_hyperparameters.yaml` reports best fitness `0.7388` at iteration 42, with precision `0.98276`, recall `0.96291`, mAP50 `0.98435`, and mAP50-95 `0.71152`.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/PhDinTimeManagement/CanteenQ-Counter.git
cd CanteenQ-Counter
```

### 2. Create a Python Environment

Python 3.11 is recommended because the notebook metadata was created with Python 3.11.8.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

### 3. Install Notebook Dependencies

The repository does not currently include a `requirements.txt`, so install the libraries used by the notebook directly:

```bash
pip install ultralytics roboflow opencv-python numpy matplotlib pillow jupyter
```

For GPU acceleration, install the PyTorch build that matches your CUDA environment before running YOLOv8 training or inference.

## Configuration

### Roboflow API Key

The dataset is already included in this repository, so a Roboflow API key is **not required** for normal local training or inference.

A Roboflow API key is only needed if you want to re-download the dataset from Roboflow. The notebook currently contains a placeholder API key value:

```python
rf = Roboflow(api_key="blocked")
```

For local work, prefer an environment variable rather than hardcoding credentials:

```bash
export ROBOFLOW_API_KEY="your-api-key"
```

```python
import os
from roboflow import Roboflow

rf = Roboflow(api_key=os.environ["ROBOFLOW_API_KEY"])
```

### Local Dataset YAML

The checked-in `CanteenQ-Counter-7/data.yaml` comes from the exported / training environment and may need path adjustment depending on where Ultralytics resolves relative paths. For repeatable local runs from the repository root, create a local dataset config:

```bash
cat > data.local.yaml <<'YAML'
path: .
train: CanteenQ-Counter-7/train/images
val: CanteenQ-Counter-7/valid/images
test: CanteenQ-Counter-7/test/images
nc: 2
names:
  - Human
  - orderKiosk
YAML
```

Use `data.local.yaml` in the training and validation examples below.

## Quick Start: image inference

Run inference on one of the included sample images using the trained checkpoint in `train103/weights/best.pt`:

```bash
python - <<'PY'
from collections import Counter
from pathlib import Path
from ultralytics import YOLO

model = YOLO("train103/weights/best.pt")
image_path = "Test_Image_Folder/VS_150.jpeg"

results = model(image_path)
Path("runs/manual").mkdir(parents=True, exist_ok=True)

for result in results:
    class_counts = Counter(int(class_id) for class_id in result.boxes.cls.cpu().tolist())
    named_counts = {result.names[class_id]: count for class_id, count in class_counts.items()}
    print(named_counts)
    result.save(filename="runs/manual/VS_150_pred.jpeg")

print("Saved annotated image to runs/manual/VS_150_pred.jpeg")
PY
```

Other sample images are available in `Test_Image_Folder/`:

```text
VA_110.jpeg
VA_120.jpeg
VS_150.jpeg
VS_160.jpeg
Z_180.jpeg
Z_70.jpeg
```

## Running the Notebook

Start Jupyter and open the main notebook:

```bash
jupyter lab Object-Detection-and-Counting-System-Cleaned.ipynb
```

The notebook contains these major sections:

1. **Dataset Import** — Roboflow dataset download workflow.
2. **Segmentation using DeepLabV3+** — external DeepLabV3+ setup, prediction, and OpenCV post-processing.
3. **YOLOv8 Object Detection Counter** — YOLOv8 installation, hyperparameter tuning, training, validation, image inference, and video counting.

Before running every cell top-to-bottom, review and update local paths. Several cells assume files are located under `HOME`, including the dataset, test images, training output directories, and the source video.

## Reproducing YOLOv8 Training

The hyperparameters below are taken from `tune/best_hyperparameters.yaml` and `train103/args.yaml`.

```bash
python - <<'PY'
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

model.train(
    data="data.local.yaml",
    epochs=100,
    lr0=0.00622,
    lrf=0.00618,
    momentum=0.80774,
    weight_decay=0.00056,
    warmup_epochs=1.8395,
    warmup_momentum=0.52433,
    box=8.45512,
    cls=0.37275,
    dfl=1.18532,
    hsv_h=0.01438,
    hsv_s=0.75444,
    hsv_v=0.37201,
    translate=0.09335,
    scale=0.29729,
    fliplr=0.38751,
    mosaic=0.92436,
)

metrics = model.val(data="data.local.yaml")
print(metrics)
PY
```

Ultralytics will write new run outputs under `runs/detect/` by default. The repository already includes historical run artifacts copied into `train103/`, `train42/`, and `tune/`.

## Hyperparameter Tuning

The notebook performs YOLOv8 hyperparameter tuning with `model.tune(...)` for 100 iterations and 10 epochs per iteration. The best hyperparameters are preserved in:

```text
tune/best_hyperparameters.yaml
```

The original tuning call uses `AdamW` and starts from `yolov8n.pt`. It also sets `save=False`, `val=False`, and `plots=False` during tuning, while retaining summary artifacts in `tune/`.

## Video Counting Workflow

The YOLOv8 video section in the notebook expects an input video at:

```text
$HOME/VSQ_4.30_OrgVideo.mov
```

That original source video is **not included** in the repository. The repository includes processed demo outputs in `media/` instead.

The notebook video workflow:

1. Opens the source video with OpenCV.
2. Processes a subset of frames using `skip_frames = int(0.05 * fps)`.
3. Runs the YOLOv8 model on selected frames.
4. Counts detections by class ID:
   - `0` → `Human`
   - `1` → `orderKiosk`
5. Draws green boxes for humans and red boxes for ordering kiosks.
6. Overlays human count, ordering-kiosk count, and estimated waiting time.
7. Writes an output video named `YOLOv8_VSQ_Object_Counter_Res.mp4`.

If no ordering kiosk is detected in a processed frame, the notebook falls back to the modal value of previously observed kiosk counts.

## DeepLabV3+ Segmentation Workflow

The segmentation section is an exploratory baseline, not the main trained model in this repository. It clones and runs an external project:

```bash
git clone https://github.com/VainF/DeepLabV3Plus-Pytorch
cd DeepLabV3Plus-Pytorch
pip install -r requirements.txt
```

The notebook then downloads pretrained checkpoints into `DeepLabV3Plus_Project/DeepLabV3Plus-Pytorch/checkpoints/` and runs:

```bash
python predict.py \
  --input ../../Test_Image_Folder \
  --model deeplabv3plus_mobilenet \
  --ckpt checkpoints/best_deeplabv3plus_mobilenet_voc_os16.pth \
  --save_val_results_to test_results
```

The segmentation output is post-processed with OpenCV by thresholding in HSV space, eroding the mask, extracting contours, and counting contours that pass area and shape filters.

## Acknowledgements

- [Roboflow](https://roboflow.com/) for dataset export tooling.
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for object detection training and inference.
- [VainF/DeepLabV3Plus-Pytorch](https://github.com/VainF/DeepLabV3Plus-Pytorch) for the segmentation implementation used by the exploratory baseline.

## Disclaimer
We make every effort to avoid capturing clear images of individuals’ faces. If you believe your rights have been infringed, please contact us immediately and we will take prompt action.
