# Live Face Detection

A real-time face detection application using OpenCV and Haar Cascade classifiers.

## Features

- Real-time face detection from webcam
- Uses OpenCV's Haar Cascade classifier
- Simple and lightweight implementation
- Cross-platform compatibility

## Requirements

- Python 3.6+
- OpenCV (cv2)
- Webcam or video input device

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/livefaceDetect.git
cd livefaceDetect
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the face detection script with the Haar cascade file:

```bash
python livefaceid.py haarcascade_frontalface_default.xml
```

### Controls

- Press 'q' to quit the application
- The application will display a window showing the video feed with detected faces highlighted in green rectangles

## Files

- `livefaceid.py` - Main face detection script
- `haarcascade_frontalface_default.xml` - Haar cascade classifier for face detection
- `requirements.txt` - Python dependencies

## How it works

1. The script captures video from the default camera (index 0)
2. Each frame is converted to grayscale for better face detection performance
3. The Haar cascade classifier detects faces in the grayscale image
4. Detected faces are highlighted with green rectangles
5. The processed frame is displayed in a window

## Troubleshooting

- Make sure your webcam is connected and working
- If you get a "camera not found" error, try changing the camera index in the script (0, 1, 2, etc.)
- Ensure OpenCV is properly installed: `pip install opencv-python`

## License

This project is open source and available under the MIT License.
