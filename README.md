# Webcam Eye-Controlled Cursor

A Python prototype that uses MediaPipe Face Mesh and OpenCV to track eye landmarks, then uses PyAutoGUI to move the pointer and trigger a click when the blink threshold is reached.

## Requirements

- Python 3.10
- A webcam
- OpenCV, MediaPipe, and PyAutoGUI
- OS permission for camera access and accessibility controls

Install the Python packages:

```bash
python -m pip install opencv-python mediapipe pyautogui
```

## Run

```bash
python main.py
```

The script uses the default camera (index 0). Stop it from the terminal with `Ctrl+C`.

## Notes

This prototype moves the system pointer and can click in the active application. Test with unsaved work closed and keep the terminal available so you can stop the process.
