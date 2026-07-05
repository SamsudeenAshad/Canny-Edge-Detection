# Task: Canny Edge Detection — Step by Step in Python

Based on: `L6.4 Canny Edge Detection Step by Step in Python.pdf`
Input images: `GS.jpg`, `charlie .jpg`

## Checklist

- [x] Add `.gitignore`
- [x] Add `task.md`
- [x] Read/extract the PDF tutorial content
- [x] Implement the Canny edge detection steps from the PDF, with comments explaining each step
      (see `canny_edge_detection.ipynb`):
  - [x] 1. Load image and convert to grayscale
  - [x] 2. Noise reduction — Gaussian blur/filter (5x5 kernel, sigma=1.4)
  - [x] 3. Gradient calculation — Sobel filters (intensity + direction)
  - [x] 4. Non-maximum suppression (edge thinning)
  - [x] 5. Double threshold (strong=255 / weak=25 / non-edges=0)
  - [x] 6. Edge tracking by hysteresis
- [x] Run the code on both provided images (executed with nbconvert; outputs saved in the notebook)
- [x] Save/show intermediate outputs of each step (per-step plots + full pipeline overview)
- [x] Explain each step of the code (markdown cells + inline comments in the notebook)
