# Weeks 1–3 Lab: Image Pixels, Filters, and Edges

Name: YOUR NAME  
Initials on card: YOUR INITIALS

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

From the repository root:

```bash
python3 weeks01-03_image_lab.py
```

Screenshot of a successful run: ![Terminal output of the lab run](docs/run_output.png)

This reads `images/original.jpg` and writes `outputs/pixel_views.png`, `outputs/adjustments.png`, and `outputs/blur_and_edges.png`. No GUI window is opened.

## Task 1: Image data

Fill these in from the script's printed output:

| Property | Value |
|---|---|
| Width | 780 |
| Height | 1040 |
| Channels | 3 |
| NumPy shape | [1040, 780, 3] |
| Pixel count | 811,200 |
| Estimated size (8 bits/channel) | 2,433,600 bytes |
| Loaded color order | BGR |

Explanation: In NumPy the shape is (height, width, channels): rows come first, so height is `shape[0]` and width is `shape[1]`. Pixel count is width × height, and the estimated size is pixel count × channels × 1 byte. `cv2.imread` returns channels in Blue, Green, Red order, so I convert to RGB before showing the image with Matplotlib.

## Task 2: Color and resolution (`outputs/pixel_views.png`)

- Downsampled size: 390 × 520 (half the original width and height)
- One detail lost when downsampled: WRITE WHAT YOU SEE (e.g., thin handwriting strokes on the card)
- One channel difference: WRITE WHAT YOU SEE (e.g., the red object looks bright in the red channel but dark in the blue channel)

## Task 3: Adjustments (`outputs/adjustments.png`)

- Brightness: add 40 to each grayscale pixel, clip to 0–255
- Contrast: multiply by 1.5, clip to 0–255
- Threshold: 127; pixels greater than 127 become white (255), all others black (0)
- Observations: WRITE WHAT YOU SEE (e.g., bright areas clip to white; threshold loses mid-gray detail)

## Task 4: Blur and edges (`outputs/blur_and_edges.png`)

- Mean blur kernel: 5×5; Sobel kernel size 3, gradient magnitude scaled to 0–255
- Edge comparison: WRITE ONE VISIBLE EDGE (e.g., the card border) and how it differs between the original and blurred results
- Detail reduced by blur: WRITE WHAT YOU SEE (e.g., the handwriting or fine texture)

## Summary of observations

2–4 sentences in your own words.

## Sources

- OpenCV documentation: https://docs.opencv.org/
- Add anything else you used.
