# Parallel Line Detection in Live Video

This project uses OpenCV to detect parallel lines (such as road lanes) in a live camera feed. The program processes each frame by converting to grayscale, isolating dark regions, detecting edges, and identifying line segments using the Hough Line Transform. Lines with similar slopes are grouped, the most common slope is selected as the parallel line pair, and a midline is drawn between them. Both the original and processed feeds are displayed in real time.

## Features

- **Parallel Line Detection**: Identifies lines with matching slopes using the Probabilistic Hough Line Transform and groups them by y-intercept.
- **Midline Calculation**: Computes and draws a midline between detected parallel lines.
- **Region of Interest**: Limits detection to a defined trapezoid region to reduce noise.
- **Real-Time Processing**: Processes and displays each frame from a live camera feed.

## How It Works

1. **Capture Frame**: Reads a frame from the default camera (`VideoCapture(0)`).
2. **Preprocess**: Converts to grayscale, applies Gaussian blur (15x15), and creates a mask isolating dark pixels (intensity 10–55).
3. **Edge Detection**: Runs Canny edge detection on the masked image.
4. **Region of Interest**: Applies a trapezoid mask to restrict the detection area.
5. **Line Detection**: Uses `HoughLinesP` to find line segments (threshold: 50, min length: 80px, max gap: 100px).
6. **Slope Grouping**: Calculates the slope of each detected line and groups similar slopes (±0.2 tolerance).
7. **Parallel Line Selection**: Finds the most frequent slope, then filters lines matching that slope (±0.1 tolerance).
8. **Y-Intercept Consolidation**: Groups matching lines by y-intercept (±20px tolerance) and draws a single consolidated line per group.
9. **Midline Drawing**: Calculates the average y-intercept of the parallel lines and draws the midline.
10. **Display**: Shows the original feed ("Camera") and the processed feed with overlays ("Lines").

## Project Structure

```
main.py   # Single-file application containing all capture, processing, detection, and display logic
```

## Usage

### Install Dependencies

```bash
pip install opencv-python numpy
```

### Run

```bash
python main.py
```

### Controls

- Press **`i`** to exit the application.
- The program also exits automatically if the video source ends.

### Output Windows

- **Camera**: Original unprocessed feed.
- **Lines**: Processed feed with:
  - White trapezoid outline — region of interest.
  - Pink/magenta lines — detected parallel lines.
  - Yellow/green line — midline between the parallel lines.

## Requirements

- Python 3.x
- OpenCV (`cv2`)
- NumPy
- A connected camera or video input device

## Reference

Based on concepts from [Building a Lane Detection System](https://medium.com/analytics-vidhya/building-a-lane-detection-system-f7a727c6694).
