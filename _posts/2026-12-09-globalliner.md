---
title: "GlobalLiner: Bi-Convex Relaxation for Large-Scale Line-based Bundle Adjustment"
date: 2026-12-04 09:00:00 +0800
categories: [Research, Projects]
tags: [3d-vision, bundle-adjustment, convex-optimization]
description: "An alternating convex-relaxation solver for jointly estimating camera poses and 3D lines, with improved robustness to initialization and scalable optimization."
pin: true
comments: false
toc: true
image:
  path: /assets/img/projects/globalliner/method.webp
  alt: "GlobalLiner alternates between independent per-line and per-camera semidefinite programs."
---

GlobalLiner is a research project on **line-based bundle adjustment**: recovering camera poses and 3D line structure from multi-view line observations. It combines bi-convex decomposition with semidefinite relaxation to reduce sensitivity to initialization and make large problems more tractable.

## Why this problem matters

Lines capture structural information in buildings, corridors, and other man-made scenes. However, jointly optimizing cameras and lines is difficult: their parameters are coupled, and both rotations and line representations introduce non-convex constraints. Local solvers can struggle when the initial reconstruction is inaccurate.

## The key idea

Instead of solving one large coupled problem, GlobalLiner alternates between two stages:

1. **Fix cameras, update lines.** Each 3D line becomes an independent optimization problem.
2. **Fix lines, update cameras.** Each camera becomes an independent optimization problem.

Each subproblem is formulated as a quadratically constrained quadratic program (QCQP), then relaxed to a convex semidefinite program (SDP). Independent subproblems within each stage can be solved in parallel. The two stages repeat until convergence.

The manuscript establishes tightness of the individual SDP relaxations under noise-free, outlier-free conditions. **This is a subproblem-level result, not an unconditional global-optimality guarantee for the complete alternating solver.**

## From initialization to reconstruction

![GlobalLiner's problem formulation, an example scene, and reconstruction progress from random initialization through iterations 2 and 5.](/assets/img/projects/globalliner/overview.webp)
_Overview from the manuscript: camera poses are shown in red and reconstructed 3D lines in gray. Successive iterations refine a random initialization._

## Results at a glance

The manuscript evaluates synthetic problems and real-world sequences from the LaMAR dataset, including CAB, HGE, and LIN.

| Evaluation | Reported finding |
|:--|:--|
| Initialization | Accurate reconstruction in the tested challenging random-initialization settings, with a larger convergence region than the compared local solvers. |
| Largest synthetic timing case | **5.19 s** for GlobalLiner, versus **53.05-221.58 s** for the compared LM-based baselines: approximately **10.2-42.7x faster** in that experiment. |
| Scaling experiment | A **20x** increase in camera-line pairs corresponds to a **16.1x** increase in measured end-to-end runtime. |
| Visual localization | Lowest pose errors and highest recall among the methods compared in the manuscript's LaMAR localization experiment. |

These numbers describe the manuscript's experimental settings, not a speedup guarantee for every dataset. The real-world BA evaluation uses reference line tracks reconstructed with LIMAP and adds virtual observations to increase connectivity; the separate localization experiment uses real observations without virtual additions.

## Scope and limitations

The theoretical tightness result assumes noise-free, outlier-free data. In the reported ablations, accuracy degrades with increased image noise and reduced observation connectivity. These conditions matter when interpreting the results or applying the method to a new scene.

## Paper and code

This page currently provides a project overview. Public paper and code links are not listed yet.
