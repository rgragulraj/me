---
title: "Robot-Orchestration"
date: "2026 – Present"
summary: "Building a library of reusable robot skills and an orchestrator that combines them to carry out multi-step instructions on the SO-101 arm."
---

**Robot-Orchestration is a working title. We are looking for a better name.**

I am building this project at [LENS Lab](https://ransml.github.io/lens-lab/) alongside [Som Sagar](https://www.linkedin.com/in/somsagar/), under the guidance of Professor [Ransalu Senanayake](https://au.linkedin.com/in/ransalu).

## The idea

Training a separate policy for every robot task takes new data and work for each task. We are exploring a library of shorter, reusable skills instead. A vision-language model receives an instruction and a camera view, chooses a skill, then checks the scene before choosing the next one. This lets the system combine skills for tasks that no single policy was trained to complete.

For example, an instruction to move one cube beside another may call a pick skill, a movement skill, and a place skill in sequence. The orchestrator must check whether each step actually worked before it continues.

## What we are building

- **Simulation and evaluation:** SO-101 tasks in MuJoCo, with scenarios that range from tabletop manipulation to containers, drawers, doors, and tools.
- **Reusable skills:** Short policies for actions such as reaching, grasping, moving, and placing objects. Each skill has a defined starting state and operating range.
- **Orchestration:** A planner that selects skills from a natural-language goal and uses new camera observations to decide what to do next.
- **Physical robot work:** A path from simulation policies to the SO-101 arm, including camera and motor calibration, policy execution, and real-world evaluation. Reliable physical task completion is still being tested.

## Questions we are working through

1. **Can a small library of skills handle new tasks and recover from failures?** Can the robot reuse the same grasp, carry, and place skills for sorting and stacking, verify each handoff, and recover from a missed grasp without restarting?
2. **How well do skills trained in simulation transfer to the real robot?** Can the SO-101 reuse a simulated skill across new object poses, and how much real-world data does it need to close any performance gap?
3. **How accurately can a live digital twin track the physical workspace?** Can joint feedback and camera observations keep the simulated arm, objects, and targets aligned with the real scene closely enough to support the task?
4. **Can the robot use its live twin to adapt while a task is underway?** If the placement tray shifts while the robot is carrying a cube, can it update the simulated scene, check a revised path, and finish the placement without starting over?
5. **Can orchestration reduce compute without sacrificing task success?** We plan to compare the reusable-skill approach with separate end-to-end policies on the same multi-step tasks.

## Tools

Python · MuJoCo · SO-101 · Robot learning · Vision-language models · Sim-to-real evaluation
