# 🔍 Smart Object Detection

A production-grade, offline-first Flutter mobile application implementing real-time edge computer vision using TensorFlow Lite (TFLite). This repository demonstrates high-performance camera streaming, asynchronous frame interception, and client-side bounding box overlay scaling with zero cloud dependencies.

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://tensorflow.org/lite)
[![Android OS](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Apple iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)](https://developer.apple.com/ios)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 📖 High-Level Summary

**Smart Object Detection** leverages on-device Deep Neural Networks (DNN) to classify, localize, and track items from a live camera stream on Android and iOS devices. By intercepting raw camera feed buffers and processing them through a lightweight TensorFlow Lite interpreter, the application renders dynamic visual indicators directly on the user viewport at native frame rates. The system architecture avoids cloud latency, ensures user privacy via fully offline computation, and eliminates runtime API expenses.

---

## 🎨 User Interface & Experience

The application is styled with a premium dark-theme interface utilizing custom layouts and dynamic widgets.

| Component | UI Design Styling | Functional Highlight |
| :--- | :--- | :--- |
| **Dashboard Home** | Deep blue-to-orange gradient styling (`Color(0xFF03045E)` to `Color(0xFFF35B04)`), glassmorphic bottom sheets, rounded action cards, and animated assets (`menu_icon.gif`). | Offers mode selection buttons for Model-A (SSD MobileNet) and Model-B (MobileNetV2 Fine-Tuned), alongside a dedicated overlay tutorial drawer. |
| **Camera Viewport** | Full-bleed, edge-to-edge camera viewport using Flutter's `OverflowBox` to automatically adjust preview buffers, maintaining correct aspect ratios across diverse hardware. | Spawns a dedicated camera stream subscription and handles lifecycle events (`dispose`, pause, resume) to free hardware camera resources cleanly. |
| **Bounding Box Overlay** | Translucent overlays with high-contrast neon borders (`rgba(247, 17, 17, 1)`) and labels. Uses mathematical scaling to calculate real-world bounding coordinates. | Implements automatic scaling to translate normalized relative predictions (`0.0 - 1.0`) into device-specific logical pixels. |
| **Skeletal Keypoints** | Light cyan circular node markers (`●`) connected by linear trajectories representing skeletal structures. | Leverages coordinate scaling to render real-time keypoint locations (e.g. nose, shoulders, elbows) for PoseNet outputs. |

---

## ⚙️ Technical Pillars & Key Features

The app is built on modular engines, loading distinct pre-compiled TFLite models depending on user selection.

| Technical Pillar | Technology | Functional Specification |
| :--- | :--- | :--- |
| **Object Detection (Model-A)** | `ssd_mobilenet.tflite` + `ssd_mobilenet.txt` | Localized bounding-box predictions for 90 standard COCO classes. Runs a Single Shot MultiBox Detector (SSD) with an input threshold of `0.4` and standard normalization values (`Mean: 127.5`, `Std: 127.5`). |
| **Electronics Classifier (Model-B)** | `mobilenet_v2_fine_tuned11.tflite` + `mobilenet_v2_fine_tuned11.txt` | Fine-tuned classification network trained to recognize 11 electronic component categories: Batteries, Capacitors, Cartridge Fuses, Circuit Breakers, Filament Bulbs, Induction Coils, Integrated Circuits, LEDs, Resistors, and Stabilizers. |
| **Human Pose Estimation** | `posenet_mv1_075_float_from_checkpoints.tflite` | Single-person pose model extracting 12 key visual joint points, calculating coordinates on live video frames for skeleton plotting. |
| **General Image Classification** | `mobilenet_v1_1.0_224.tflite` + `mobilenet_v1_1.0_224.txt` | Standard ImageNet classifier labeling 1000 general categories. Outputs text labels with raw real-time confidence scores. |
| **Async Frame Processing** | `camera` + `flutter_tflite` (Interpreter Engine) | Subscribes to the live YUV/RGB camera frame streams. Pushes raw byte arrays asynchronously to the TFLite background thread, controlled via a lock flag (`isDetecting`) to prevent thread choking. |

---

## 📊 System Architecture

The following diagram illustrates the data flow, from the hardware camera buffer capture to real-time coordinate plotting on the Flutter rendering tree.

```mermaid
graph TD
    %% Class Definitions
    classDef ui fill:#02569B,stroke:#0175C2,stroke-width:2px,color:#fff;
    classDef core fill:#FF6F00,stroke:#E65100,stroke-width:2px,color:#fff;
    classDef ml fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:#fff;
    classDef utility fill:#795548,stroke:#5D4037,stroke-width:2px,color:#fff;

    subgraph UI_Layer ["📱 User Interface Layer"]
        H["HomePage (Mode Selector)"]:::ui
        DS["DetectScreen (Viewport Host)"]:::ui
        BB["BndBox (Canvas Painter)"]:::ui
    end

    subgraph Camera_Pipeline ["⚙️ Frame Pipeline & Processing"]
        CAM["Camera Stream (ImageStream)"]:::utility
        FC["Frame Controller (isDetecting Flag)"]:::utility
    end

    subgraph TFLite_Engine ["🧠 TensorFlow Lite Runtime"]
        TFL["Tflite Interpreter Hub"]:::ml
        SSD["detectObjectOnFrame (SSD MobileNet)"]:::ml
        FTM["detectObjectOnFrame (Fine-Tuned V2)"]:::ml
        PN["runPoseNetOnFrame (PoseNet)"]:::ml
        MN["runModelOnFrame (MobileNet V1)"]:::ml
    end

    %% Data Flow Connections
    H -->|User Selects Mode| DS
    DS -->|Starts preview stream| CAM
    CAM -->|Raw plane byte list| FC
    FC -->|If isDetecting = false, lock & process| TFL
    
    TFL -->|Execute API| SSD
    TFL -->|Execute API| FTM
    TFL -->|Execute API| PN
    TFL -->|Execute API| MN
    
    SSD -->|Raw detections list| BB
    FTM -->|Raw detections list| BB
    PN -->|Skeletal keypoints| BB
    MN -->|Top-k classification strings| BB

    BB -->|Render relative widgets| DS
    FC -.->|Unlock on inference complete| CAM

    %% Style assignments
    class H,DS,BB ui;
    class CAM,FC utility;
    class TFL,SSD,FTM,PN,MN ml;
```

---

## 📁 Directory Structure

Below is the layout of the project, focusing on core source directories and models.

```
object_detection/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── analysis_options.yaml
├── pubspec.yaml                 # Dependencies and assets specification
├── android/
│   ├── app/
│   │   ├── build.gradle          # Configures noCompress 'tflite' (critical)
│   │   └── src/
│   └── build.gradle
├── assets/                       # Models and labels dictionary
│   ├── logo.png                  # Application logo
│   ├── menu_icon.gif             # Top AppBar animated menu asset
│   ├── ssd_mobilenet.tflite      # Object detection model (COCO)
│   ├── ssd_mobilenet.txt         # 90 COCO classes
│   ├── mobilenet_v1_1.0_224.tflite # Image classification model (ImageNet)
│   ├── mobilenet_v1_1.0_224.txt  # 1000 ImageNet classes
│   ├── mobilenet_v2_fine_tuned11.tflite # Hardware model
│   ├── mobilenet_v2_fine_tuned11.txt    # 11 electronic components classes
│   └── posenet_mv1_075_float_from_checkpoints.tflite # Skeletal estimation model
├── ios/
│   └── Runner/
│       └── Info.plist            # App permissions layout (Camera permissions)
├── lib/
│   ├── main.dart                 # Application initialization point
│   ├── home.dart                 # Main Menu with selection and Instruction Sheets
│   ├── detect_screen.dart        # Screen coordinating Camera & bounding overlays
│   ├── camera.dart               # Stream handler and TFLite execution thread
│   ├── bndbox.dart               # Canvas mapping & coordinate normalizer
│   ├── models.dart               # Model constants registry
│   └── about.dart                # Details description screen
└── test/
    └── widget_test.dart          # Smoke widgets tests
```

---

## 🛠️ Installation & Setup Guide

Ensure your development station meets the requirements before deployment.

### 📋 Prerequisites

* **Flutter SDK**: `>=2.19.2 <3.0.0`
* **Dart SDK**: Automatically packaged with the verified Flutter SDK version.
* **Physical Device**: Physical Android/iOS device is required. Emulators do not support the real-time camera streaming features correctly without simulated inputs.

### 📱 OS Configuration

#### Android Setup
1. Open [android/app/build.gradle](file:///c:/Users/shivu/OneDrive/Desktop/Obj_det/android/app/build.gradle).
2. Verify that `aaptOptions` is configured to prevent compression of TFLite models. If not present, add it inside the `android` block:
```groovy
android {
    ...
    aaptOptions {
        noCompress 'tflite'
        noCompress 'lite'
    }
}
```

#### iOS Setup
To prevent immediate crashes during camera initializations, add camera access keys to your [ios/Runner/Info.plist](file:///c:/Users/shivu/OneDrive/Desktop/Obj_det/ios/Runner/Info.plist):
1. Open `ios/Runner/Info.plist` and insert the following keys inside the `<dict>` block:
```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required for real-time edge object detection.</string>
<key>NSMicrophoneUsageDescription</key>
<string>Microphone access is required for video capabilities.</string>
```

---

### 🚀 Running the App

Follow these commands to deploy the app locally:

1. **Get Dependencies**
   ```bash
   flutter pub get
   ```

2. **Connect Device**
   Ensure your physical device is connected, development mode is active, and verified by Flutter:
   ```bash
   flutter devices
   ```

3. **Run Application**
   ```bash
   flutter run
   ```

4. **Compile Production Releases**
   * **Android (APK)**:
     ```bash
     flutter build apk --split-per-abi
     ```
   * **iOS (IPA)**:
     ```bash
     flutter build ipa
     ```

---

## 🧪 Verification and Testing

### Unit & Integration Testing
Run the command below to trigger tests:
```bash
flutter test
```

> [!NOTE]
> The current default `test/widget_test.dart` is a template counter test. Since the app relies on hardware integrations (such as the camera), you can write unit tests for the mathematical bounds calculations.

Here is an example snippet showing how to test the coordinate transformation logic of the bounding box system:

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('Bounding box scaling computes correct ratios for screen sizes', () {
    // Layout simulation bounds
    const double screenH = 800.0;
    const double screenW = 400.0;
    const int previewH = 640;
    const int previewW = 480;

    double scaleW, scaleH;
    if (screenH / screenW > previewH / previewW) {
      scaleW = screenH / previewH * previewW;
      scaleH = screenH;
    } else {
      scaleH = screenW / previewW * previewH;
      scaleW = screenW;
    }

    // Assert ratios are calculated correctly
    expect(scaleH, equals(800.0));
    expect(scaleW, closeTo(600.0, 0.1));
  });
}
```

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](file:///c:/Users/shivu/OneDrive/Desktop/Obj_det/LICENSE) file for more information.
