# Reinforcement Learning Framework

## PPO-Based Stabilization Model

### State Representation

The state vector includes:

- Position (p)
- Linear velocity (v)
- Orientation quaternion (q)
- Angular velocity (ω)
- Wind disturbance vector (w)

---

### Action Space

Continuous motor thrust commands mapped through AirSim's rotor model.

---

### Reward Structure

The reward penalizes:

- Angular velocity magnitude
- Rotational variance
- Position drift
- Excessive control effort

---

### Optimization Objective

The PPO policy maximizes expected discounted return under stochastic wind disturbances while maintaining bounded state behavior.