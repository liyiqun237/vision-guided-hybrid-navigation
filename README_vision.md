# Vision-Guided Hybrid Navigation for Mobile Robots

An autonomous navigation system developed for the *Digital Image Processing* coursework at HIT Shenzhen.
This project implements a hybrid control strategy combining **ROS** and **OpenCV** to achieve robust lane tracking, obstacle avoidance, and target following in structured environments.

![FSM](docs/figures/fsm.png)
*Fig.1: Finite State Machine managing vision-guided hybrid navigation.*

## Key Innovations
Unlike standard pure-pursuit lane tracking, this system addresses the "feature loss" problem in sharp L-turns by introducing a **Vision-Event-Triggered Motion Planning** scheme:
1. **Closed-Loop Cruising:** PID-based lane centering using ROI scanning.
2. **Event-Triggered Avoidance:** When the 2nd cone is detected (pixel mutation in ROI), the system triggers a pre-defined **Motion Primitive** ("Turn → Slide → Straighten") instead of relying on blind timers.
3. **Visual Servoing:** Automatic mode switching to track digits (0,1,2) based on contour area thresholds (>2000 px).

## System Architecture
- **OS:** Ubuntu 20.04 + ROS Noetic
- **Perception:** OpenCV 4.x (HSV Conversion, Gaussian Blur, Morphological Ops)
- **Control:** PID Controller + Finite State Machine (6 States)
- **Hardware:** Differential Drive Robot + Monocular Camera

## Algorithm Pipeline

### 1. Image Preprocessing
- RGB → HSV conversion for illumination robustness
- 5×5 Gaussian kernel smoothing
- Morphological opening to remove salt-and-pepper noise

### 2. Lane Detection (State 0)
- ROI extraction (lower portion of frame)
- Left/right boundary scanning from image centerline
- Midline fitting → deviation error → PID input

### 3. Hybrid Motion Control (State 1-5)
- Cone counting via pixel mutation detection in右下 ROI
- Trigger condition: `cone_count == 2`
- Execute motion primitive sequence: turn → translate → straighten

### 4. Digit Recognition & Tracking (State 6 → 7)
- Full-frame contour detection (`findContours`)
- Filter contours by area (>2000 px)
- Select largest black contour as digit target
- Calculate centroid → lateral error → PID angular velocity control

## Tuned Parameters
All key parameters are documented in [`config/params.yaml`](config/params.yaml).

| Parameter | Value | Purpose |
|-----------|-------|---------|
| HSV_H_min | 0 | Red cone lower bound |
| HSV_H_max | 18 | Red cone upper bound |
| HSV_S_min | 63 | Saturation threshold |
| HSV_V_min | 96 | Value threshold |
| Gray_Threshold | 100 | Digit binarization |
| Area_Threshold | 2000 px | Digit detection trigger |
| PID_Kp | 0.005 | Lane tracking gain |
| ROI_Height | 60% | Lower frame ROI |
| Image_Resolution | 672×376 | Camera capture |

## Performance Metrics
- **Obstacle Trigger Accuracy:** 100% (10/10 successful detections at the 2nd cone)
- **Mode Switching:** Millisecond-level transition from cruising to digit-following
- **Lane Tracking:** Stable oscillation < ±5 px under PID control
- **HSV Robustness:** Effective under both bright classroom and dim corridor lighting

## Experimental Insights
1. **Parameter Tuning Challenge:** Illumination changes significantly affect threshold stability; manual tuning has limitations.
2. **ROI Design:** Proper ROI selection drastically reduces computational load while maintaining detection reliability.
3. **Future Work:** Introduce Otsu's adaptive thresholding to improve environmental adaptability.

## Disclaimer
This repository serves as a **documentation archive**. The core logic was implemented during the coursework. This repo preserves the architectural design, parameter tuning logs, and experimental results for academic review. Selected reference snippets may be included under original copyright notices.

## References
1. Gonzalez, R.C., Woods, R.E. *Digital Image Processing* (4th Ed.). Pearson, 2018.
2. Bradski, G., Kaehler, A. *Learning OpenCV 3*. O'Reilly Media, 2017.
3. Yoon, S., et al. "Lane detection and tracking for autonomous navigation." *ICCAS*, IEEE, 2012.

## License
MIT License — Copyright (c) 2026 Yiqun Li

## Contact
Yiqun Li (李逸群) – HIT Shenzhen Automation
GitHub: [@liyiqun237](https://github.com/liyiqun237)
