# Cube Detection — YOLOv8

Real-time detection of a single LEGO-style cube, built for a robot-arm
pick-and-place project. The model returns a 2D bounding box around the cube.

## Model

| | |
|---|---|
| Architecture | YOLOv8n |
| Task | Object detection |
| Classes | 1 (`cube`) |
| Input size | 512 x 512 |
| Training | 25 epochs |
| Weights | `best.pt` (6.5 MB) |

## Try it

Open the notebook in Colab and run the four cells. Nothing to install.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ali-2030-i/cube-detector/blob/main/detect_cube.ipynb)

1. Install `ultralytics` and check the GPU.
2. Choose the model file.
3. Detect on a batch of images, four per row.
4. Live camera stream, running until you stop it.

## Results

`results.pdf` shows 24 detections on real photos, at confidences from 0.65 to 0.95.

## Files

```
best.pt             trained weights
detect_cube.ipynb   Colab notebook
results.pdf         detection examples
```

## Notes

The model detects the cube as one box around the whole piece, at every size
from 1x1 to 4x4 and every colour it was trained on.

It reports 2D bounding boxes only. Turning those into 3D coordinates for the
arm is a separate step.
