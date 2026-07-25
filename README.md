# Gesture-Based Media Controller using Computer Vision

A real-time touchless media control system that enables users to interact with media players using intuitive hand gestures. The project leverages Computer Vision and Human–Computer Interaction (HCI) principles to provide seamless playback, volume, and seek controls through a webcam.

---

## Features

-  Real-time hand detection using MediaPipe
-  Gesture recognition from hand landmarks
-  Play / Pause control
-  Volume adjustment
-  Forward / Rewind (Seek)
-  Exponential Moving Average (EMA) smoothing
-  Stability buffering for robust gesture recognition
-  Real-time HUD feedback

---

## Technologies Used

- Python
- OpenCV
- MediaPipe
- NumPy
- PyAutoGUI

---

## System Pipeline

```
Webcam
      │
      ▼
Frame Capture
      │
      ▼
Hand Detection (MediaPipe)
      │
      ▼
Landmark Extraction
      │
      ▼
Gesture Recognition
      │
      ▼
EMA Smoothing + Stability Buffer
      │
      ▼
Action Mapping
      │
      ▼
Media Player Control
```

---

## Supported Gestures

| Gesture | Action |
|----------|--------|
| Pinch | Play / Pause |
| Vertical Movement | Volume Up / Down |
| Horizontal Movement | Forward / Rewind |

---

## Project Structure

```
Gesture-Based-Media-Controller/
│
├── gesture_control.py
│
├── screenshots/
│
├── requirements.txt
│
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/khushinesari/Gesture-Based-Media-Controller.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run

```bash
python main.py
```

---

## Results

- Real-time gesture recognition
- Smooth cursor-free interaction
- Stable gesture execution using EMA filtering
- Robust performance under varying lighting conditions
- Classification accuracy of approximately **85–90%**

---

## Future Improvements

- Multi-hand gesture recognition
- Custom gesture training
- Presentation mode
- Smart TV integration
- Voice + Gesture multimodal interaction

---

## Applications

- Human–Computer Interaction (HCI)
- Accessibility systems
- Smart homes
- Touchless interfaces
- Interactive kiosks
- Media control

---

## Author

**Medha Venkatesh**