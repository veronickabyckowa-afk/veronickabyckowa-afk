# Computer Vision for Analog Instrument Verification

**Bachelor's thesis · Kazan Federal University · 2026**

An engineering research project on an automated workstation for metrology technicians, designed to read analog electrical instruments from camera images and assist with verification procedures.

## Problem

Legacy analog instruments often lack a digital communication interface. A technician must read a pointer scale, enter measurements, compare readings with reference values, calculate errors and prepare a verification report. The project explores how to automate repetitive observation and data processing while retaining human control over reference settings and the final decision.

## Approach

The thesis describes a Python desktop application with separate modules for camera capture, image processing, scale analysis, pointer detection, OCR, calculation, storage and reporting.

```mermaid
flowchart TD
    A[Camera frame] --> B[Grayscale and image preprocessing]
    B --> C[Scale region and pivot localization]
    C --> D[Pointer detection]
    D --> E[Angular refinement and scale mapping]
    E --> F[Measurement and reference comparison]
    F --> G[Error calculations and history]
    G --> H[Draft verification report]
    H --> I[Human review]
    C --> J[Scale text OCR]
    J --> E
```

### Computer vision pipeline

- Convert camera frames to grayscale; reduce noise using Gaussian smoothing, adaptive thresholding and morphological operations.
- Locate the scale region and estimate the pointer rotation center using contours and geometric features.
- Detect line candidates using a probabilistic Hough transform, with a contour-based alternative; the thesis also describes brightness-profile analysis for angular refinement.
- Convert the detected angle to a physical reading using calibrated scale endpoints.
- Use EasyOCR to recognize scale markings and instrument labels.
- Compare the recognized value with a reference signal, store results and generate draft reports.

### Software architecture

| Component | Responsibility |
| --- | --- |
| CameraManager / CameraWidget | Capture and display camera frames |
| ImageProcessor | Image preprocessing |
| ScaleAnalyzer | Scale localization and rotation center |
| ArrowDetector | Pointer detection and angle-to-value mapping |
| OCREngine | Text recognition |
| ErrorCalculator / CalibrationEngine | Error computation and verification workflow |
| DatabaseManager | Local measurement storage |
| MainWindow / AmmeterApp | Desktop interface and orchestration |

**Thesis technology stack:** Python 3.9, OpenCV 4.8, NumPy 1.24, EasyOCR 1.7, PyQt6 6.4, SQLite and Matplotlib.

## Experimental results reported in the thesis

The following values are taken from the thesis, not independently reproduced benchmarks or production deployment results. Testing was limited to a single center-zero analog ammeter/voltmeter with a calibrated geometry.

| Metric | Manual method | Automated method |
| --- | ---: | ---: |
| Total verification time (10 control points) | 870 s | 188 s |
| Mean error in method comparison | 0.26 mV | 0.19 mV |
| Repeatability (standard deviation) | 0.15 mV | 0.08 mV |
| Measurement time per control point | 14 s | 8 s |

The reported reduction in total verification time is **78.4%**. In the optimal-lighting experiment (550 lux), the thesis separately reports 96.8% successful readings, a mean absolute recognition error of 0.16 mV and a maximum error of 0.34 mV. Those results are specific to the tested configuration.

## Limitations and future work

- The prototype was evaluated on one instrument geometry; different instruments require calibration and further validation.
- Lighting, camera alignment, parallax, scratches and reflections affect recognition quality.
- A rigid camera mount and additional validation on diverse instruments are needed before industrial deployment.
- The system assists the technician; it is not a certified measuring instrument and does not replace professional verification or approval.

## Portfolio scope

This page summarizes the academic project in English. It does not publish the original thesis, proprietary plant data, original application source code or internal documentation. No production deployment is claimed. The original source repository is not available in this portfolio at present.

## Academic reference

Bykova, V. A. (2026). *Development of an Automated Workstation for a Metrology Department* (English shortened title). Bachelor's thesis, Kazan Federal University. Software design and experimental results are summarized from chapters 3 and 4.
