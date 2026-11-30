# Measuring a shoe from a photo

A small experiment on measuring a shoe's length from one photo with a reference card (86 x 54 mm library card). It is a simplified flat-plane version of the scale and perspective problem behind measuring feet from phone photos.

## What it does

1. Finds the card (by its rectangular shape) and the shoe (biggest blob in a brightness mask) with OpenCV.
2. **Part 1:** simple pixels-per-millimeter scale from the card.
3. **Part 2:** homography maps the card's corners to a rectangle in mm and is applied to the shoe outline.

## Run it

Dependencies:
```
pip install opencv-python numpy matplotlib jupyter
```

Put your photo in the same folder as `photo_measure.ipynb`, set `IMAGE_PATH` and `TRUE_OBJECT_LENGTH_MM` (measured with a ruler), and run all cells. If the card is not found, run `debug_card_search(img, mask)` or set `MANUAL_CARD_CORNERS`.

## Result (one straight phote, one tilted photo, true length 320 mm)

| Method | Length | Error |
|---|---|---|
| Single scale (straight) | 326.8 mm | +2.1 % |
| Single scale (tilted) | 294.7 mm | -7.9 % |
| Homography (tilted) | 354.7 mm | +10.9 % |

## Interpretation & Limitations

The homography is supposed to be exact only in the card's plane, but a shoe is 3D. Its raised parts are projected too far away (likely the Part 2 overestimate), while Part 1 ignores the tilt, so things farther from the camera look smaller (likely the underestimate). This is a hypothesis: I have not yet repeated the test with a flat object. Measuring a 3D shape properly needs several views and minimizing reprojection error.
