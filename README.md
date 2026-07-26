# Vision-Guided Hybrid Navigation for Mobile Robots

An autonomous navigation system developed for the *Digital Image Processing* coursework at HIT Shenzhen.
This project implements a hybrid control strategy combining **ROS** and **OpenCV** to achieve robust lane tracking, obstacle avoidance, and target following in structured environments.

![FSM Control](docs/figures/fsm_diagram.png)
*Fig 1: Finite State Machine managing the transition between cruising, obstacle avoidance, and target locking.*

## Key Innovations
Unlike standard pure-pursuit lane tracking, this system addresses the "feature loss" problem in sharp L-turns by introducing a **Vision-Event-Triggered Motion Planning** scheme:
1.  **Closed-Loop Cruising:** PID-based lane centering using ROI scanning.
2.  **Event-Triggered Avoidance:** When the 2nd cone is detected (pixel mutation in ROI), the system triggers a pre-defined **Motion Primitive** ("Turn-Slide-Straighten") instead of relying on blind timers.
3.  **Visual Servoing:** Automatic mode switching to track digits (0,1,2) based on contour area thresholds (>2000 px).

## System Architecture
- **OS:** Ubuntu 20.04 + ROS Noetic
- **Perception:** OpenCV 4.x (HSV Conversion, Gaussian Blur, Morphological Ops)
- **Control:** PID Controller + Finite State Machine (6 States)
- **Hardware:** Differential Drive Robot + Monocular Camera

## Performance Metrics
- **Obstacle Trigger Accuracy:** 100% (10/10 successful detections at the 2nd cone).
- **Mode Switching:** Millisecond-level transition from cruising to digit-following upon target appearance.
- **HSV Tuning:** Optimal thresholds identified: H:[0,18], S:63, V:96 (Red Cones); Gray Thresh: 100 (Digits).

## Project Structure
- `docs/`: Contains the full technical report and presentation slides detailing the algorithm design and experimental analysis.
- `config/`: Stores tuned parameters (HSV ranges, PID gains, area thresholds).

## Challenge & Insight
A major challenge was balancing computational load and real-time performance. We solved this by optimizing **ROI (Region of Interest)** designs—restricting cone counting to the lower-right corner of the frame. This significantly reduced CPU usage while maintaining detection reliability.

## Disclaimer
This repository serves as a **documentation archive**. While the core logic was implemented during the coursework, this repo focuses on preserving the architectural design, parameter tuning logs, and experimental results for academic review.

## Contact
Yiqun Li (李逸群) - HIT Shenzhen Automation
GitHub: [@liyiqun237](https://github.com/liyiqun237)

- **Lab Report (EN, PDF, in-browser preview):**  
  [final_report_EN.pdf](https://raw.githack.com/liyiqun237/vision-guided-hybrid-navigation/main/docs/final_report_EN.pdf)