---
title: "ICRA × WBCD 2026: Dual-Arm Picking with a Unitree G1"
date: 2026-06-20 10:00:00 +0800
categories: [Systems, Manipulation]
tags: [embodied-ai, manipulation, unitree-g1, reinforcement-learning]
description: "A dual-arm logistics picking system on the Unitree G1 that handles shelves at several heights, with a VR teleoperation path and an RL-based grasp policy. Third place, Shanghai round."
toc: true
---

The ICRA × WBCD 2026 logistics picking track asks a humanoid robot to take objects off multi-level racks and move them elsewhere. The difficulty is not any single grasp — it is doing it from **several body postures**, with different object geometries, and keeping the whole pipeline stable under real-world sensor and communication noise.

Our team placed **third** in the Shanghai round.

## What the system had to do

- Pick and transport objects from racks at three effective heights: standing, bending, and squatting.
- Handle objects whose shape and size differ enough that one end effector cannot cover them all.
- Run reliably enough that a failure mid-episode does not end the attempt.

## What I worked on

### Dual-arm manipulation on the G1

Built out the grasping and transport behaviour on the **Unitree G1** so the robot could reach into racks from each of the three postures, rather than assuming a single fixed stance.

### A VR remote-operating path

I designed the teleoperation route used to drive and inspect the robot: a servo-driven stereo camera pair mounted on the robot's head, so that **head pose drives camera motion**, with the first-person view streamed to a PICO headset. That gave an operator the right viewpoint without a fixed external camera rig.

### Heterogeneous end effectors

The shelves are not uniform, so a single gripper could not serve all of them. The design pairs a **five-finger dexterous hand** on one arm with an **extended two-finger gripper** on the other:

- the dexterous hand for fine manipulation of objects on the middle and upper shelves;
- the longer gripper for reaching objects on the low shelves, where the robot is bent over and the arm has less room to manoeuvre.

### Data collection and policy training

For the low-shelf, bent-over case, I collected and organised manipulation data, took part in the reinforcement-learning training loop, and validated the resulting policies on the real robot, looking at how stable each motion was in execution rather than only in simulation.

I also assembled the **episode formatting** for the collected data: first-person images, task instructions, and robot state and action streams, organised into episodes in the format later VLA training expects.

## What carried over

The parts of this that generalise are the ones I would keep: end-effector choice as a function of reach geometry, teleoperation as a way to get viewpoint-correct data cheaply, and episode schemas decided early enough that the data stays usable when the training target changes.
