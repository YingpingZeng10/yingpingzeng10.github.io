---
title: "A Multi-Sensor Fusion Perception Platform"
date: 2025-10-15 10:00:00 +0800
categories: [Systems, Perception]
tags: [multi-sensor-fusion, lidar, event-camera, slam]
description: "Bringing LiDAR, RGB, event, and inertial sensing into one time-aligned, spatially calibrated frame, and running LiDAR-inertial odometry on top of it."
toc: true
---

A perception stack is only as good as the alignment underneath it. This platform collects LiDAR, RGB, event-camera, and GNSS/IMU data for the same scene, and the work was mostly in making those four streams agree on **when** and **where** each measurement happened.

## Hardware

- **Livox** LiDAR
- **FLIR** industrial camera
- **Prophesee** event camera
- **GNSS/IMU**

Each has its own internal clock, its own rate, and its own notion of where it sits in space, which is the whole problem.

## Time synchronisation

The sensors do not share a time base, so alignment was handled per pair according to what each supports:

- **LiDAR–GNSS** over **PTP**, which gives sub-millisecond agreement without external wiring.
- **RGB and event cameras** triggered in hardware from an **STM32**, giving a shared **20 Hz** frame boundary instead of a software-side estimate.

Hardware triggering matters here because the alternative — timestamping on arrival — folds transport jitter directly into the sync error, and that error is exactly what a fusion filter cannot distinguish from real motion.

## Spatial calibration

With time aligned, the remaining question is where each sensor is:

- **LiDAR–RGB** extrinsics,
- **Event–RGB** extrinsics,

both brought into a single sensor reference frame so that a point, an image pixel, and an event can be referred to the same coordinate system.

## Localization on top

With the platform calibrated, **FAST-LIO** provides LiDAR–IMU odometry, mapping, and real-time state estimation on the real system — trajectory output and an environment map produced online rather than reconstructed after the fact.

## What the platform is for

The point of assembling it was to have a single calibrated capture rig that downstream work can rely on: the event camera for fast motion, the LiDAR for geometry, RGB for appearance, and inertial data to bridge them. Getting the time base right first is what makes the rest of the stack testable — otherwise every downstream bug is ambiguous between the algorithm and the alignment.
