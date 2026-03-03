# System Architecture

## High-Level Stack


Python PPO Agent
⇅ RPC
Cosys-AirSim Plugin
⇅
Unreal Engine Physics


---

## Components

### Simulation Layer

- Unreal Engine 5.5.4
- Multirotor rigid-body dynamics
- Wind disturbance injection

### Control Layer

- PPO policy network
- State-space stabilization control
- Reward shaping penalties

### Communication Layer

- RPC client–server interface
- Sensor streaming (IMU, position, velocity)
- Motor thrust command transmission

---

## Closed-Loop Interaction

At each timestep:

1. State acquired from AirSim  
2. PPO computes control action  
3. Motor thrust applied  
4. Physics updated  
5. New state returned  

This forms a nonlinear feedback control loop learned via policy gradients.