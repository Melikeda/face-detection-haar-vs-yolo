# Face Detection under Challenging Conditions: Haar Cascade vs YOLO

Face detection and people counting with a classical detector (Haar Cascade) and a deep learning detector (YOLOv8n-face), tested with three image enhancement methods.

**Research question:** Does an image that looks visually better always produce higher face-detection accuracy?

**Short answer:** No.

## Method
- **Data:** 30 photos, 103 faces, 6 categories (normal, low light, backlight, small, occluded, decoy)
- **Detectors:** OpenCV Haar Cascade, YOLOv8n-face (pretrained, not fine-tuned)
- **Enhancements (Y channel):** brightness/contrast, histogram equalization (own NumPy implementation), CLAHE
- **Evaluation:** IoU ≥ 0.50, precision, recall, F1, counting MAE, runtime

## Results (original images)
| Detector | Precision | Recall | F1 | MAE | Time (ms, CPU) |
|---|---|---|---|---|---|
| Haar | 0.484 | 0.447 | 0.465 | 1.73 | 1794 |
| YOLO | 0.891 | 0.796 | **0.841** | 0.83 | **190** |

## Key findings
- Enhancement helped most in low light: YOLO F1 rose from 0.848 to 0.971.
- No method solved backlight.
- CLAHE made Haar worse (false positives rose from 49 to 65).

## Project structure
```
notebooks/
  00_label_visualization.ipynb   # ground-truth label check
  01_raw_image_detection.ipynb   # detection on original images
  02_image_enhancement.ipynb     # enhancement + detection
  03_evaluation.ipynb            # metrics and result tables
  04_interface.ipynb             # demo interface
results/                         # result tables (CSV)
```

## Running
The notebooks were developed on Google Colab (CPU).
```bash
pip install -r requirements.txt
```
The dataset is **not included** for privacy reasons. To run the notebooks, use your own images with YOLO-format labels and update the paths.

Models: [haarcascade_frontalface_default.xml](https://github.com/opencv/opencv/tree/4.x/data/haarcascades), [yolov8n-face](https://github.com/akanametov/yolo-face) (release 1.0.0).

## Team
- [Zeynep Sağlam](https://github.com/zeynepsgllm)
- [Melike Eda Külahcı](https://github.com/Melikeda)
- [Büşra Oykut](https://github.com/busraoykut)

Digital Image Processing course project, Department of Computer Engineering, Düzce University (2026). Instructor: Pakize Erdoğmuş.

AI tools (Claude, Roboflow auto-label) assisted with parts of the code, the report and the annotation.
