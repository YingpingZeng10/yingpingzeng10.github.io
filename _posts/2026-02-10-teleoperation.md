---
title: "Teleoperation for a Humanoid: VR Whole-Body and Vision-Only"
date: 2026-02-10 10:00:00 +0800
categories: [Systems, Teleoperation]
tags: [teleoperation, embodied-ai, smpl, unitree-g1]
description: "Two pipelines for turning human motion into robot motion — a VR tracking path for whole-body control, and a single-RGB-camera path built on SMPL motion estimation."
toc: true
---

Teleoperation does double duty in embodied AI: it lets a human drive the robot when autonomy is not ready, and it produces the demonstration data that later training depends on. I built two versions of it, one that assumes a tracking device and one that assumes only a camera.

## VR whole-body teleoperation

The first pipeline uses **PICO VR** hardware to capture full-body human motion and map it onto the robot in real time.

The non-obvious work is the coordinate bookkeeping. The tracking device and the robot controller live in different reference frames with different conventions, so the pipeline has to:

- transform the tracking frame into the robot control frame, consistently across every joint;
- retarget human body proportions onto the robot's kinematics, so the same motion means the same thing on a differently shaped body;
- stream the result fast enough that the operator's motion and the robot's motion stay perceptibly in sync.

I also built the data side: **synchronised recording** of VR tracking data, robot state, and task progress, so an episode can be replayed or turned into training data without reconstructing timing after the fact.

### Failure modes

Teleoperation looks fine in a demo and degrades under real use. The problems I worked through, and the reason each matters:

- **Tracking loss** — a dropped frame silently produces a wrong target pose.
- **Latency** — delay turns operator corrections into overshoot.
- **Pose jitter** — small tracking noise becomes visible robot motion.

Filtering and state handling for these did more for perceived stability than any change to the mapping itself.

## Vision-only teleoperation

The second pipeline removes the tracking suit entirely: **a single RGB camera** replaces the device, and motion is recovered from images.

The chain runs through pose priors, cropping, and mesh recovery:

1. **2D pose prior** detection, with pre-cropping around the body.
2. **Batch cropping** of body and hands, to get resolution where the motion actually is.
3. **Decoder pruning** to keep the per-frame cost low enough for online use.
4. **Static mesh reconstruction**, then **MHR → SMPL** mapping.
5. **SMPL motion parameters** fed into the **SONIC** whole-body controller.

The failure analysis here is different from the VR case, because the errors are perceptual rather than temporal:

- hand tracking dropping out when the hand is small, fast, or in front of the body;
- self-occlusion, where a limb disappears behind the torso;
- viewpoint changes, which shift the prior and the crop;
- motion jitter, and the latency introduced by the recovery stage itself.

Each of these propagates into the controller, so I traced where in the chain a bad frame originated rather than treating the output as a single signal.

## Why both exist

They trade off in opposite directions. VR gives accurate, low-latency pose but requires hardware and a prepared operator. A camera gives portability — any recording becomes a demonstration — but pays for it in reconstruction error and delay. Keeping the two pipelines side by side made it clear which errors belong to the sensing modality and which belong to the retargeting, which is the useful distinction when deciding what to fix.
