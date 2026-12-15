**English** | [Türkçe](README.tr.md)

# RAC-LAB ROVER — Autonomous Unmanned Ground Vehicle

**TEKNOFEST 2026 Unmanned Ground Vehicle (UGV) Competition · Best Design Award**

A fully autonomous ground vehicle built by the Kapsül RAC-LAB ROVER Team at the
Robotics, Automation and Control R&D Laboratory (RAC-LAB), Konya Technical University.
It runs a ROS 2 software stack for mapless local navigation, multi-sensor fusion,
real-time perception and an autonomous laser aiming turret.

> This repository is a project showcase. The source code is kept in a private
> repository; code access can be shared on request.

<p align="center">
  <img src="images/vehicle.jpeg" alt="The RAC-LAB ROVER vehicle" width="480"/>
</p>

<!-- PHOTO / VIDEO PLACEHOLDER: add a competition-day photo or a link to a demo video here -->

---

## Results

At **TEKNOFEST 2026 Güneydoğu (Southeast), Unmanned Ground Vehicle Competition**:

- **Best Design Award**
- The **first and only team** to clear the sliding obstacle
- Hit the target **dead center** in the shooting task
- The **first and only team** to finish the course autonomously on competition day

---

## The Challenge

The competition course combines several autonomous tasks in one run:

| Section | Task |
|:-------:|:-----|
| 1 | Free driving on a straight track |
| 2–4 | Sign detection and speed adaptation |
| 5 | Cone slalom (zig-zag maneuver) |
| 6 | Passing a sliding obstacle (moving at 20 cm/s) |
| 7 | Bounded curve (correct lane following) |
| — | Laser aiming / shooting at a concentric-circle target |

<p align="center">
  <img src="images/senaryo.png" alt="Competition course" width="720"/>
</p>

---

## System Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        ROVER SOFTWARE STACK (ROS 2)                      │
│                                                                          │
│  SENSORS                    NAVIGATION                                   │
│  2x RPLidar S2         ──▶  dual-LiDAR scan merging                      │
│  ZED 2 stereo camera   ──▶  rf2o laser odometry + EKF sensor fusion      │
│  2x IMU                     frontier "carrot" goal generator (C++)       │
│                             Nav2 MPPI controller + local costmap         │
│                             anti-stall and motion decoupling (C++)       │
│                                                                          │
│  PERCEPTION                 CONTROL                                      │
│  YOLOv8 (ONNX) cone and     Behavior Tree orchestration                  │
│  sign detection             PID corridor following (C++)                 │
│  concentric target          autonomous laser aiming + pan-tilt turret    │
│  detection (OpenCV)                                                      │
└──────────────────────────────────────────────────────────────────────────┘
```

### Navigation

- **Mapless local navigation:** a C++ node analyzes the merged LiDAR scan in a forward
  sector and places a dynamic "carrot" goal ahead of the vehicle. A bridge node turns
  it into an interpolated path for the Nav2 **MPPI** controller.
- **Anti-stall protection:** detects when the vehicle stops moving under load and
  ramps the command up step by step.
- **PID corridor following:** an alternative mode that keeps the vehicle centered
  between obstacles, with emergency avoidance.
- **Hardware-free testing:** a C++ simulator synthesizes the slalom, sliding obstacle
  and curve sections with a raycast LiDAR, so the stack can be tested on a desktop
  without Gazebo.

### Sensor Fusion

- Two RPLidar S2 units are merged into a single scan.
- ZED stereo camera odometry, 2 IMUs, 2 LiDARs and rf2o laser odometry are fused in a
  single **Extended Kalman Filter** for unified, robust odometry.

### Perception — Sign Reading

A YOLOv8s model reads the 13 course sign classes (numbers 1–11, STOP, and a
crossed-out 11). A stable-reading layer only confirms a sign after it is seen in
several consecutive frames, which prevents false triggers.

| Metric (validation set, 612 unseen images) | Value |
|:--|:--:|
| mAP@50 | 0.992 |
| mAP@50-95 | 0.944 |
| Precision / Recall | 0.98 / 0.98 |
| Speed | 31.6 FPS (RTX 3050) |

The model kept mAP@50 = 0.992 under artificially degraded conditions (red signs,
dark, strong sun, blur, noise). The model runs on a Jetson with ONNX Runtime or TensorRT.

### Autonomous Laser Aiming (Air Defense System task)

- Detects the concentric-circle target on the ZED camera image and **zooms in on it**
  to find the center with sub-pixel accuracy (about 0.11 px center error in a
  synthetic test).
- A state machine runs **SEARCH → ALIGN → FIRE → DONE**. Aiming is done with the laser
  off; the gimbal is locked and receives no movement commands while the laser is on.
- Integrates with the electronics team's micro-ROS / STM32 pan-tilt turret through a
  config-driven ROS 2 adapter, without changing their interface.

<!-- PHOTO / VIDEO PLACEHOLDER: add a short clip of the turret locking onto the target -->

---

## Vehicle

<p align="center">
  <img src="images/ktr.png" alt="Vehicle dimensions" width="640"/>
</p>

---

## Tech Stack

| Area | Tools |
|:--|:--|
| Middleware | ROS 2 Humble, Ubuntu 22.04 |
| Navigation | Nav2 (MPPI controller, costmap 2D), custom C++ nodes |
| Localization | robot_localization EKF, rf2o laser odometry, TF2 |
| Perception | YOLOv8, ONNX Runtime, TensorRT, OpenCV, ZED SDK |
| Behavior | BehaviorTree.CPP |
| Hardware | 2x RPLidar S2, ZED 2 stereo camera, 2x IMU, NVIDIA Jetson, STM32 (micro-ROS) |
| Languages | C++17, Python 3 |

---

## My Role

**Ahmet Selim İlhan** — Autonomous Systems Software Developer (September 2025 – present)

- Fused ZED stereo camera odometry, 2 IMUs, 2 LiDARs and rf2o laser odometry in a
  single EKF to obtain unified and robust odometry.
- Worked on the team's map-free local mapping approach and an original waypoint
  assignment algorithm that enabled autonomous navigation on a course with dynamic
  obstacles.
- Developed the autonomous targeting software of the vehicle's Air Defense System using
  OpenCV and YOLO based target detection on the ZED camera image, and designed the
  system's control interface.

GitHub: [aSelim-Ilhan](https://github.com/aSelim-Ilhan)

---

<p align="center">
  <strong>Kapsül RAC-LAB ROVER Team</strong><br/>
  RAC-LAB, Konya Technical University
</p>
