# GPS-Denied Autonomous Drone Stabilization — Technical Wiki

## Overview

This repository implements a reinforcement-learning-based stabilization framework for multirotor drones operating in GPS-denied environments.

The system integrates:

- High-fidelity rigid-body simulation (Unreal Engine + Cosys-AirSim)
- PPO-based learning control
- Stochastic wind disturbance injection
- Multi-phase stability evaluation
- Interactive technical documentation platform

This Wiki provides detailed technical insight into:

- Architecture design
- Control logic
- Mathematical stability interpretation
- Experimental workflow
- Evaluation methodology
- Reproducibility configuration

---

## System Summary

The core objective is to maintain bounded rotational and translational stability under stochastic wind disturbances without GPS correction.

The framework is simulation-first and designed as a foundation for future real-world transfer.