---
title: "OpenClaw: An Agent System for Embodied Instruction Following"
date: 2026-04-18 10:00:00 +0800
categories: [Systems, Embodied Agents]
tags: [embodied-ai, agents, unitree-g1, ros2]
description: "Integrating the OpenClaw agent framework with a Unitree G1 so that natural-language instructions reach real robot execution through a shared skill layer."
toc: true
---

Most agent demonstrations stop at the point where the model produces a plan. The work here was the part after that: making an agent's decisions actually land on a physical robot, repeatedly, without the task logic getting tangled into the motor control below it.

## The architecture

I integrated the **OpenClaw** agent framework with the **Unitree G1** to build an embodied system connecting natural-language instructions to real execution.

The design separates three layers:

1. **Agent layer** — interprets the instruction and decides what to do next.
2. **Shared service layer** — navigation, perception, speech, interaction, and grasping, each wrapped as a callable **skill** with a stable interface.
3. **Robot execution layer** — the G1 itself, receiving commands and returning state.

The service layer is the load-bearing part. Because each capability is exposed as a uniform skill rather than a bespoke call, the agent does not need to know which subsystem implements what, and the lower layers do not need to change when the task logic does. It is what keeps instruction handling and motor control from leaking into each other.

## Grasping as a full chain

The grasp path runs end to end: the **LinkerBot-06** dexterous hand paired with **AnyGrasp**, from target identification through grasp pose generation, motion planning, and execution on the real robot. Each stage is a separate skill, so a failure can be localised instead of failing the whole episode.

## Bringing it up on real hardware

The system was developed against a simulation loop but validated on the G1, and most of the effort went into the gap between them. Recurring problems:

- **Heading offset** — the robot's estimated orientation drifting from its commanded frame.
- **Sensor dropout** — intermittent loss of the states the skill layer depends on mid-task.
- **CAN bus anomalies** — communication faults between the controller and the arm and hand hardware.
- **Long-horizon task failure** — individual skills succeeding while the composed task does not, typically from accumulated state error rather than any single bad call.

I traced each of these to its source and fixed them, and the result was a system that held up in the real robot environment rather than only in the simulator.

## What I took from it

Agent-driven robotics fails at the seams. The instruction-following part is comparatively well behaved; what breaks is the interface between a skill and the robot, and the accumulated drift over a long task. Designing for that — uniform interfaces, per-skill failure, explicit state checks — mattered more than the model's planning quality.
