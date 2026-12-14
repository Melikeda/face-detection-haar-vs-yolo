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

## Figures
![F1 score per category on original images](figures/f1_per_category.png)

![Change in F1 per enhancement method](figures/f1_change_by_enhancement.png)

*Values taken from the project report (Tables 5 and 6).*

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

## How to reproduce
The notebooks were developed on Google Colab (CPU only). To install the pinned dependencies locally:
```bash
pip install -r requirements.txt
```

1. Create the folder `MyDrive/face-detection-project` in Google Drive. The notebooks expect this path; change `PROJECT_DIR` at the top of each notebook if yours differs.
2. Add your own data. The original dataset is **not included** because it contains photos of people.
   ```
   face-detection-project/
   ├── data/
   │   ├── images/     # one sub-folder per category (e.g. 1_normal, 2_lowlight, ...)
   │   └── labels/     # YOLO-format <image_name>.txt files + face_counts.csv
   ├── code/models/    # filled automatically by notebook 01
   └── results/        # CSV outputs written by notebooks 01-03
   ```
3. Run the notebooks in order, `00` to `04`. Notebook 01 downloads the models ([haarcascade_frontalface_default.xml](https://github.com/opencv/opencv/tree/4.x/data/haarcascades) from OpenCV 4.x and [yolov8n-face](https://github.com/akanametov/yolo-face), release 1.0.0) into `code/models/`.
4. Some demo cells (notebooks 01, 02 and 04) read extra example photos from a `test_teacher/` folder. These are not included; skip those cells or point them at your own images.

Detection is deterministic: the same images and settings always give the same boxes.

## Team
- [Zeynep Sağlam](https://github.com/zeynepsgllm)
- [Melike Eda Külahcı](https://github.com/Melikeda)
- [Büşra Oykut](https://github.com/busraoykut)

Digital Image Processing course project, Department of Computer Engineering, Düzce University (2026). Instructor: Pakize Erdoğmuş.

AI tools (Claude, Roboflow auto-label) assisted with parts of the code, the report and the annotation.

## License
Released under the [GNU Affero General Public License v3.0](LICENSE). It is the same license family as Ultralytics YOLO, which this project uses.
