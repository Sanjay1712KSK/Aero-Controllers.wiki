# Reproducibility Guide

## Running the Simulation

1. Launch Unreal Engine project
2. Ensure Cosys-AirSim plugin is enabled
3. Start simulation environment
4. Launch Python PPO client
5. Monitor training logs

---

## Running Evaluation

1. Load trained PPO checkpoint
2. Select wind regime
3. Execute evaluation script
4. Export performance metrics and graphs

---

## Notes

- Ensure toolchain compatibility with UE 5.5.4
- CUDA-enabled GPU required for accelerated PPO training
- RPC communication must be active before policy rollout