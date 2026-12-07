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

How do we make one skill start reliably where the previous skill ends? How can the orchestrator detect a failed action and recover? Can the same small library handle new object positions and longer tasks while using less compute than a separate end-to-end policy for each task? These are the questions guiding our experiments.

## Tools

Python · MuJoCo · SO-101 · Robot learning · Vision-language models · Sim-to-real evaluation
