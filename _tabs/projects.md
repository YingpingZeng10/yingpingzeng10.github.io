---
title: Projects
icon: fas fa-flask
order: 0
---

Selected research projects in 3D vision and geometric optimization.

## GlobalLiner

**Bi-Convex Relaxation for Large-Scale Line-based Bundle Adjustment**

[![GlobalLiner's alternating line-only and camera-only optimization.](/assets/img/projects/globalliner/method.webp)](/posts/globalliner/)

GlobalLiner jointly estimates camera poses and 3D lines from multi-view observations. Alternating convex relaxations break the coupled problem into independent, parallelizable subproblems, improving robustness to initialization and scalability in the reported experiments.

- **Method:** bi-convex decomposition with per-line and per-camera SDP relaxations.
- **Theory:** tight individual relaxations under noise-free, outlier-free conditions.
- **Evaluation:** synthetic reconstruction, LaMAR scenes, and visual localization.

[Explore the project and results](/posts/globalliner/)
