# Subway Surfers Virtual Hand-Gesture Controller

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Tasks%20API-0097A7)](https://developers.google.com/mediapipe)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Real-time touchless game controller powered by **MediaPipe Tasks Hand Landmarker** (`hand_landmarker.task`) and `pynput` that translates directional hand swipes and gestures into keyboard arrow commands.

![Demo](./Demo.gif.gif)

## Key Features
- **MediaPipe Tasks API Compatibility**: Uses the modern `hand_landmarker.task` runtime (compatible with Python 3.13) for low-latency hand keypoint tracking.
- **Real-Time Keyboard Synthesis**: Maps upward, downward, left, and right hand movements to `pynput` key presses for hands-free gameplay.

## Project Structure
```
Subway-Surfer-Virtual-Controller/
├── Subway-Surfer Virtual Controller/Virtual_controller.py  # Gesture-to-key controller
├── hand_landmarker.task                                    # MediaPipe hand landmark model
├── Demo.gif.gif                                            # Gameplay demo
└── requirements.txt
```

## Tech Stack
Python · OpenCV · MediaPipe Tasks · `pynput` · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Subway-Surfer-Virtual-Controller.git
cd Subway-Surfer-Virtual-Controller
pip install -r requirements.txt
python "Subway-Surfer Virtual Controller/Virtual_controller.py"
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
