# HandID

### A Computer Vision–Powered Hand Biometric Identification System

\<p align="center">
&#x20; \<strong>See the hand. Understand its geometry. Recognize its patterns.\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python">
&#x20; \<img src="[https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge\&logo=opencv\&logoColor=white)" alt="OpenCV">
&#x20; \<img src="[https://img.shields.io/badge/MediaPipe-Hand%20Landmarks-4285F4?style=for-the-badge&logo=google&logoColor=white](https://img.shields.io/badge/MediaPipe-Hand%20Landmarks-4285F4?style=for-the-badge\&logo=google\&logoColor=white)" alt="MediaPipe">
&#x20; \<img src="[https://img.shields.io/badge/PySide6-Desktop%20GUI-41CD52?style=for-the-badge&logo=qt&logoColor=white](https://img.shields.io/badge/PySide6-Desktop%20GUI-41CD52?style=for-the-badge\&logo=qt\&logoColor=white)" alt="PySide6">
&#x20; \<img src="[https://img.shields.io/badge/Storage-Encrypted-2EA44F?style=for-the-badge&logo=lock&logoColor=white](https://img.shields.io/badge/Storage-Encrypted-2EA44F?style=for-the-badge\&logo=lock\&logoColor=white)" alt="Encrypted Storage">
\</p>

---

## Overview

**HandID** is an experimental hand-biometric identification system built with Python, computer vision, and real-time machine learning.

Instead of relying on passwords, PINs, or conventional visual recognition, HandID explores a different approach: analyzing the geometric structure and visual characteristics of the human hand to create and compare biometric profiles.

The project combines real-time hand landmark detection, geometric feature extraction, palm texture analysis, gesture-based liveness challenges, and encrypted local profile storage into a unified desktop application.

What makes HandID interesting is the combination of multiple biometric signals rather than relying on a single measurement.

It doesn't simply detect a hand.

It builds a representation of its structure, analyzes its characteristics, and compares the extracted information against previously registered profiles.

Designed with a modern desktop interface and a modular architecture, HandID brings several computer vision and biometric-processing concepts together in one experimental application.

## Core Features

### 1. Hand Biometric Analysis

HandID extracts and analyzes multiple characteristics of a detected hand.

Its biometric pipeline combines:

- Hand geometry and proportional measurements.
- Finger and palm structure analysis.
- Relative distances between anatomical landmarks.
- Palm texture pattern extraction.
- Left-hand and right-hand classification.
- Multi-sample biometric comparison.

Rather than treating a hand as a simple collection of pixels, HandID converts visual information into structured biometric representations.

### 2. 21-Point Hand Landmark Detection

Powered by Google's MediaPipe Hand Landmarker, HandID tracks 21 anatomical landmarks for each detected hand.

These landmarks provide the foundation for geometric analysis and visualization.

The system works with both image-space and world-space landmark coordinates.

This enables HandID to calculate relative proportions and construct a normalized representation of the hand.

### 3. 3D Hand Point Cloud

One of HandID's most interesting features is its 3D hand representation.

Using the detected landmarks, the application generates a point cloud through geometric interpolation along hand connections and selected triangular regions.

The resulting representation contains hundreds of points derived from the original landmark structure.

Features include:

- Normalized 3D coordinates.
- Anatomical alignment.
- Geometric interpolation.
- Duplicate-point removal.
- Interactive point-cloud visualization.

The point cloud provides a more detailed geometric representation than the original 21 landmarks alone.

**Note:** These points are computationally interpolated from MediaPipe landmarks, not independently measured 3D surface scans.

### 4. Palm Texture Recognition

HandID also explores texture-based biometric matching.

The palm image is geometrically aligned into a normalized 128 × 128 representation.

The processing pipeline includes:

- Affine image transformation.
- Contrast Limited Adaptive Histogram Equalization (CLAHE).
- Gaussian filtering.
- Multi-orientation Gabor filtering.
- Texture response encoding.
- Local texture similarity comparison.

Multiple texture samples are collected during registration and subsequently used during identification.

This approach allows the system to combine geometric information with visual palm characteristics.

### 5. Gesture-Based Liveness Challenges

HandID includes an interactive gesture-based liveness stage.

During identification and registration, users are prompted to perform different hand gestures.

Supported challenges include:

- Make a fist.
- Show a peace sign.
- Point with your index finger.
- Raise three fingers.
- Make a rock sign.

The application evaluates the detected finger configuration against the expected gesture.

This adds an interactive verification layer to the biometric workflow.

**Important:** Gesture challenges are experimental and do not provide guaranteed protection against prerecorded videos, virtual cameras, or sophisticated presentation attacks.

### 6. Real-Time Biometric Scanning

The camera pipeline continuously processes incoming frames and provides visual feedback.

The application evaluates several environmental and tracking conditions, including:

- Lighting conditions.
- Image sharpness.
- Hand distance.
- Frame stability.
- Hand visibility.
- Hand positioning.

A visual HUD displays landmark connections, scanning progress, quality indicators, and verification results.

Camera processing runs in a dedicated Qt worker thread to keep the interface responsive.

### 7. Encrypted Local Profile Storage

Biometric profiles are stored locally using Fernet symmetric authenticated encryption from the Python Cryptography library.

The storage system includes:

- Encrypted biometric profiles.
- Locally generated encryption keys.
- Profile registration and deletion.
- Identification history.
- CSV history export.

No external biometric database or hosted recognition service is required by the current implementation.

**Security note:** The encryption key is stored alongside the encrypted profile database. Consequently, this implementation should not be considered secure against an attacker who obtains the entire data directory. The history file is also not encrypted.

### 8. Modern Desktop Interface

HandID uses PySide6 to provide a dedicated desktop experience.

The interface includes:

| Section  | Description                                            |
| -------- | ------------------------------------------------------ |
| Scanner  | Live camera feed and biometric scanning                |
| Profiles | Registered identities and 3D point-cloud visualization |
| History  | Previous registration and identification events        |
| Settings | Camera selection and recognition configuration         |

The interface uses a dark visual theme, real-time indicators, animated scanning elements, and dedicated feedback components.

---

## How It Works

HandID follows a multi-stage biometric workflow.

```mermaid
flowchart TD
    A["Camera Input"] --> B["MediaPipe Hand Detection"]
    B --> C["21 Hand Landmarks"]
    C --> D["Hand Validation"]
    D --> E["Gesture-Based Liveness"]
    E --> F["Geometric & Texture Extraction"]
    F --> G["Biometric Feature Comparison"]
    G --> H{"Registration or Identification?"}
    H -->|Registration| I["Encrypted Profile Storage"]
    H -->|Identification| J["Similarity Scoring"]
    J --> K["Verification Decision"]
    I --> L["Session History"]
    K --> L
```

### Registration

1. The user provides a profile name and selects the hand.
2. HandID detects and validates the hand.
3. The user completes the gesture challenges.
4. The system collects multiple hand samples.
5. Geometric and palm texture features are extracted.
6. A 3D point cloud is generated.
7. A duplicate-profile check is performed.
8. The biometric profile is encrypted and stored locally.

### Identification

1. The camera detects the presented hand.
2. HandID evaluates hand visibility and tracking quality.
3. The user completes the required liveness challenges.
4. The system collects new biometric samples.
5. Extracted features are compared with compatible registered profiles.
6. Similarity scores are calculated.
7. The configured threshold and matching margin determine the experimental verification result.

---

## Biometric Matching Model

HandID combines two primary feature categories.

| Feature       | Contribution |
| ------------- | -----------: |
| Hand geometry |          45% |
| Palm texture  |          55% |

The geometric component evaluates normalized landmark distances and structural proportions.

The texture component compares encoded palm texture representations using local matching.

The final score is calculated from the combined geometric and texture similarity values.

The current implementation uses a configurable acceptance threshold, with a default value of 60%.

A separate matching-margin condition is also applied to reduce ambiguous identification decisions.

**These values are implementation parameters, not scientifically validated biometric accuracy measurements.**

---

## Technology Stack

| Technology   | Purpose                                      |
| ------------ | -------------------------------------------- |
| Python       | Core application and biometric processing    |
| OpenCV       | Image processing and camera operations       |
| MediaPipe    | Real-time hand landmark detection            |
| NumPy        | Numerical computation and geometric analysis |
| PySide6      | Desktop GUI and application architecture     |
| Qt Threads   | Asynchronous camera processing               |
| Cryptography | Encrypted local biometric storage            |
| Pytest       | Automated testing                            |

### External Model

HandID downloads the MediaPipe Hand Landmarker model automatically during its first launch if it is not already available.

The model is stored locally in the application's data directory.

---

## Project Structure

```text
HandID/
│
├── handid/
│   ├── __main__.py
│   ├── camera.py
│   ├── biometrics.py
│   ├── session.py
│   ├── storage.py
│   ├── config.py
│   ├── constants.py
│   │
│   └── ui/
│       ├── __init__.py
│       ├── window.py
│       ├── theme.py
│       ├── hud.py
│       ├── cloud.py
│       ├── guide.py
│       └── ring.py
│
├── tests/
│   ├── test_core.py
│   └── test_flow.py
│
├── data/
│   ├── hand_landmarker.task
│   ├── profiles_v2.bin
│   ├── key.bin
│   ├── history.jsonl
│   └── settings.json
│
├── requirements.txt
├── setup.bat
├── run.bat
├── setup.sh
├── run.sh
└── README.md
```

The `data/` directory is created automatically when the application initializes.

---

## Installation

### Requirements

- Python 3.11 or Python 3.12.
- A working webcam.
- Windows or a compatible Linux environment.
- Internet connectivity for the initial MediaPipe model download.
- Sufficient system resources for real-time computer vision processing.

### Windows

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/HandID.git
cd HandID
```

**2. Run the installation script**

```bat
setup.bat
```

This script creates a virtual environment, upgrades pip, and installs the required dependencies.

**3. Launch HandID**

```bat
run.bat
```

Alternatively, double-click `run.bat`.

### Linux

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/HandID.git
cd HandID
```

**2. Install dependencies**

```bash
bash setup.sh
```

**3. Launch the application**

```bash
bash run.sh
```

---

## Configuration

HandID provides configurable recognition and camera settings through its Settings interface.

| Setting             |   Default | Description                         |
| ------------------- | --------: | ----------------------------------- |
| Camera index        |         0 | Select the camera device            |
| Match threshold     |       60% | Minimum configured similarity score |
| Liveness challenges |         4 | Number of gesture challenges        |
| Challenge timeout   | 8 seconds | Configured challenge duration       |
| Flip hand detection |  Disabled | Invert left/right classification    |

Settings are persisted locally in `data/settings.json`.

---

## Testing

HandID includes automated tests covering important parts of its processing and storage pipeline.

Run the tests from the project root:

```bash
python -m pytest
```

The current test suite covers:

- 3D point-cloud generation.
- Texture encoding and decoding.
- Texture self-similarity.
- Encrypted profile storage.
- Registration and identification workflow.
- Repeated failed-attempt behavior.

---

## Privacy & Security

Privacy is an important design consideration in HandID.

The current implementation is designed around local processing and local biometric storage.

- Biometric profiles are encrypted before being written to disk.
- Profile management happens locally.
- Identification history is stored locally.
- No remote biometric database is integrated.
- The MediaPipe model is downloaded on first launch.

However, local storage and encryption do not automatically make an application production-secure.

The encryption key is stored in the same data directory as the encrypted profiles, and session history is currently stored without encryption.

HandID should therefore be treated as an experimental biometric application, not a production identity provider.

---

## Current Limitations

HandID is an experimental project, and its capabilities should be evaluated accordingly.

Known limitations include:

- Recognition thresholds have not been calibrated against a representative biometric dataset.
- No formal False Acceptance Rate (FAR) or False Rejection Rate (FRR) evaluation has been performed.
- The 3D point cloud is interpolated from detected landmarks.
- Gesture-based liveness is not resistant to all spoofing methods.
- Palm texture matching can be affected by lighting, camera quality, positioning, and image conditions.
- The local encryption key is stored alongside the encrypted database.
- No production-grade biometric security certification is claimed.

These limitations are important when interpreting identification scores.

---

## Development Philosophy

HandID was built around a simple engineering idea:

**A biometric system should not depend on just one characteristic when multiple complementary signals can be analyzed.**

By combining geometric structure, palm texture, real-time landmark tracking, and interactive gesture challenges, the project explores how different computer vision techniques can work together in a single identification pipeline.

The goal is not simply to detect a hand, but to investigate how its measurable characteristics can be transformed into a structured and comparable biometric representation.

---

## Contributing

Contributions, bug reports, technical discussions, and ideas are welcome.

If you are interested in computer vision, biometric systems, image processing, or Python desktop development, you are welcome to explore the codebase.

Some areas that could benefit from future research include:

- More robust biometric feature extraction.
- Improved palm texture normalization.
- Dataset-based recognition evaluation.
- Stronger presentation-attack detection.
- Better key management and encrypted storage.
- Performance optimization.
- Cross-platform packaging.
- Expanded automated testing.

Please open an issue before making major architectural changes.

---

## References & Documentation

HandID is built using several established computer vision and software development technologies.

- [MediaPipe Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker) — Hand landmark detection and world-coordinate tracking.
- [OpenCV Documentation](https://docs.opencv.org/) — Image processing and computer vision.
- [PySide6 Documentation](https://doc.qt.io/qtforpython-6/) — Qt-based Python desktop applications.
- [NumPy Documentation](https://numpy.org/doc/) — Numerical computation.
- [Python Cryptography Documentation](https://cryptography.io/en/latest/) — Fernet encryption and cryptographic primitives.
- [Pytest Documentation](https://docs.pytest.org/) — Automated testing.

---

## License

No license has been specified in the current repository.

Until a license is added, the project should be treated as copyrighted with all rights reserved. Please contact the repository owner regarding reuse or redistribution.

---

\<p align="center">   \<strong>HandID\</strong>   \<br>   Exploring the intersection of biometrics, computer vision, and intelligent identification.   \<br>\<br>   Built with Python. Driven by curiosity. Designed for exploration. \</p>
