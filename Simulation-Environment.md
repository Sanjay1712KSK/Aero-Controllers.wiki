# Simulation Environment

## Simulation Stack

- Unreal Engine 5.5.4
- Cosys-AirSim (April 2025 release)
- RPC-based client–server communication

---

## Wind Modeling

Wind regimes used:

- Calm
- Stochastic Smooth
- Strong Gust
- Mixed

Wind is injected per timestep using stochastic processes to ensure disturbance generalization.

---

## Physics

- Full 6-DOF rigid-body dynamics
- Quaternion orientation updates
- Torque-based rotor modeling
- Numerical integration via Unreal Engine physics engine