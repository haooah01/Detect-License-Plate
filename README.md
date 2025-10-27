# Detect License Plate

This repository contains a small lab-style workflow for detecting a Vietnamese motorbike license plate using OpenCV.  
All steps are documented in the Jupyter notebook and an exported HTML report so you can inspect both the code and the output figures.

## Repository Layout
- `license_plate_detection.ipynb` – interactive notebook that implements the detection pipeline step by step.
- `license_plate_detection_executed.ipynb` – executed copy of the notebook (with saved outputs).
- `license_plate_detection_executed.html` – static HTML report generated from the executed notebook.
- `bienso1.jpg` – sample photo used in the notebook.
- `Lab detect bien so xe may.pdf` – original lab handout (Vietnamese).

## Getting Started
1. Create and activate a Python 3.8+ environment.
2. Install dependencies:
   ```bash
   pip install opencv-python matplotlib imutils notebook
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `license_plate_detection.ipynb` and run all cells to reproduce the detection pipeline.

If you only need to review the results, open `license_plate_detection_executed.html` in your browser.

## Next Steps
- Feed the extracted license plate ROI into an OCR engine (e.g., Tesseract) to recognize the characters.
- Extend the pipeline to handle multiple images or video streams.
