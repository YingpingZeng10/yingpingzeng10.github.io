---
title: Projects
icon: fas fa-flask
order: 0
---

Work in two threads: **research** on the geometric foundations of 3D vision, and **systems** that put perception and control onto real robots.

## Research

### GlobalLiner — Bi-Convex Relaxation for Large-Scale Line-based Bundle Adjustment

[![GlobalLiner's alternating line-only and camera-only optimization.](/assets/img/projects/globalliner/method.webp)](/posts/globalliner/)

GlobalLiner jointly estimates camera poses and 3D lines from multi-view observations. Alternating convex relaxations break the coupled problem into independent, parallelizable subproblems, improving robustness to initialization and scalability in the reported experiments.

- **Method:** bi-convex decomposition with per-line and per-camera SDP relaxations.
- **Theory:** tight individual relaxations under noise-free, outlier-free conditions.
- **Evaluation:** synthetic reconstruction, LaMAR scenes, and visual localization.

[Explore the project and results](/posts/globalliner/)

## Systems

### ICRA × WBCD 2026 — Dual-Arm Picking with a Unitree G1

Bimanual picking and transport from multi-level racks with a humanoid robot, standing, bending, and squatting. **Third place**, Shanghai round.

- **Control:** dual-arm manipulation on the Unitree G1 across three body postures.
- **Teleoperation:** head-mounted cameras driving robot motion, with first-person video streamed to a PICO headset.
- **Hardware:** a five-finger dexterous hand and an extended two-finger gripper, chosen per shelf height.
- **Data:** manipulation episodes collected, formatted, and used for RL policy training and sim-to-real validation.

[Read more](/posts/wbcd-bimanual-picking/)

### OpenClaw — An Agent System for Embodied Instruction Following

An agent layer that turns natural-language instructions into robot execution, built by integrating the OpenClaw agent framework with the Unitree G1.

- **Architecture:** a shared service layer over navigation, perception, speech, interaction, and grasping, exposed to the agent as callable skills.
- **Grasping:** LinkerBot-06 dexterous hand with AnyGrasp, from target identification to grasp pose, motion planning, and execution.
- **Robustness:** joint debugging on the G1 — heading offset, sensor dropout, CAN bus anomalies, long-horizon task failures.

[Read more](/posts/openclaw-embodied-agent/)

### Teleoperation — VR Whole-Body and Vision-Only

Two ways of capturing human motion as robot motion, one with a VR tracker and one with a single RGB camera.

- **VR:** PICO VR whole-body capture, with tracking-frame to robot-control-frame transformation and motion retargeting for real-time teleoperation.
- **Vision-only:** monocular RGB replaces the tracking suit, from 2D pose prior cropping through MHR-to-SMPL mapping into a whole-body controller.
- **Data:** synchronized recording of tracking data, robot state, and task progress for downstream policy training.

[Read more](/posts/teleoperation/)

### Multi-Sensor Fusion Perception Platform

A platform that brings LiDAR, RGB, event, and inertial sensing into one time-aligned, spatially calibrated frame.

- **Sensors:** Livox LiDAR, FLIR industrial camera, Prophesee event camera, GNSS/IMU.
- **Time sync:** PTP for LiDAR–GNSS, STM32 hardware triggering for RGB and event cameras at 20 Hz.
- **Calibration:** LiDAR–RGB and event–RGB extrinsics, unified into a single sensor frame.
- **Localization:** FAST-LIO for LiDAR–IMU odometry, mapping, and real-time state estimation.

[Read more](/posts/multisensor-perception-platform/)
