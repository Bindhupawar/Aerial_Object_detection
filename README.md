# Aerial Object Detection using YOLOv8

## Overview

Developed an aerial object detection system using YOLOv8 to detect 10 object classes in UAV imagery from the VisDrone2019 dataset. The project focuses on fine-tuning, controlled experimentation, and evaluation of object detection performance in dense aerial scenes.

## Key Results

| Model | Precision | Recall | mAP@50 | mAP@50–95 |
|---|---:|---:|---:|---:|
| YOLOv8n | 0.415 | 0.308 | 0.284 | 0.159 |
| **YOLOv8s** | **0.525** | **0.392** | **0.396** | **0.225** |

YOLOv8s improved mAP@50 from **0.284 to 0.396**, a relative improvement of approximately **39.4%** over the YOLOv8n baseline.

The YOLOv8s model achieved **0.786 mAP@50 for car detection**.

## Dataset

VisDrone2019 UAV object detection dataset:

- 6,471 training images
- 548 validation images
- 1,610 test images
- 10 object classes

Classes: `pedestrian`, `people`, `bicycle`, `car`, `van`, `truck`, `tricycle`, `awning-tricycle`, `bus`, `motor`

## Methodology

1. Prepared the VisDrone2019 dataset in YOLO detection format.
2. Established a YOLOv8n baseline.
3. Experimented with training data scale, image resolution, augmentation, and hyperparameters.
4. Fine-tuned YOLOv8s on the full training set for 60 epochs at 640×640 resolution.
5. Evaluated performance using Precision, Recall, mAP@50, and mAP@50–95.
6. Compared YOLOv8n and YOLOv8s to evaluate the effect of increased model capacity.
7. Generated confusion matrices, metric curves, and qualitative prediction visualizations.

## Final YOLOv8s Performance

| Class | mAP@50 |
|---|---:|
| Pedestrian | 0.429 |
| People | 0.333 |
| Bicycle | 0.130 |
| **Car** | **0.786** |
| Van | 0.452 |
| Truck | 0.375 |
| Tricycle | 0.283 |
| Awning-tricycle | 0.156 |
| Bus | 0.566 |
| Motor | 0.451 |

Overall:

- Precision: **0.525**
- Recall: **0.392**
- mAP@50: **0.396**
- mAP@50–95: **0.225**

## Results

### Training Results

![Training Results](results/results.png)

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### Normalized Confusion Matrix

![Normalized Confusion Matrix](results/confusion_matrix_normalized.png)

### Precision, Recall, F1 and PR Curves

![Precision Curve](results/BoxP_curve.png)

![Recall Curve](results/BoxR_curve.png)

![F1 Curve](results/BoxF1_curve.png)

![Precision-Recall Curve](results/BoxPR_curve.png)

## Prediction Examples

Five representative YOLOv8s prediction outputs are provided in `results/predictions/`.

## Model

The final trained model is available at `weights/best.pt`.

- Architecture: YOLOv8s
- Input size: 640×640
- Training epochs: 60
- Training images: 6,471
- Classes: 10
- Parameters: 11.1M
- Framework: PyTorch / Ultralytics

## Applications

- UAV-based traffic monitoring
- Aerial surveillance
- Vehicle and pedestrian detection
- Automated aerial scene analysis

## Limitations

Performance varies across object categories. Large and frequently occurring classes such as cars achieve stronger detection performance, while smaller and less frequent classes such as bicycles and awning-tricycles remain challenging in dense aerial scenes.

## Future Improvements

Potential directions include higher-resolution training, small-object detection techniques, class balancing, and further augmentation or architecture experiments.

## Repository Structure

```text
Aerial-Object-Detection/
├── README.md
├── VisDrone.yaml
├── requirements.txt
├── results/
│   ├── results.png
│   ├── results.csv
│   ├── BoxPR_curve.png
│   ├── BoxF1_curve.png
│   ├── BoxP_curve.png
│   ├── BoxR_curve.png
│   ├── confusion_matrix.png
│   ├── confusion_matrix_normalized.png
│   └── predictions/
└── weights/
    └── best.pt
```

## Technologies

Python · PyTorch · Ultralytics YOLOv8 · Computer Vision · Object Detection