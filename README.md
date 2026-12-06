# ppo-parking

Autonomous car parking environment built with **Unity (2019.3)** and **Unity ML-Agents (PPO)**.

An RL agent learns to steer, accelerate, and brake a WheelCollider-based vehicle into a randomly selected empty parking slot while avoiding parked cars, barriers, and obstacles.

## Project Structure

```text
Assets/
├── Scripts/
│   ├── AutoParkAgent.cs       # ML-Agents Agent (observations, actions, rewards)
│   ├── CarController.cs       # WheelCollider-based steering, motor, and braking
│   ├── ParkingLot.cs          # Slot occupancy state & alignment-based completion check
│   └── SimulationManager.cs   # Randomized slot occupancy & agent spawning per episode
├── Models/                    # Vehicle & environment 3D assets
└── Materials/                 # Surface and skybox materials
ProjectSettings/               # Unity project configuration (2019.3.12f1)
```

## RL Environment Formulation

### Observation Space (18-dimensional vector)
Collected per step in `AutoParkAgent.CollectObservations`:
- Normalized agent world position (`3`)
- Target parking slot position in agent local coordinates (`3`)
- Normalized rigidbody velocity in agent local coordinates (`3`)
- Normalized direction vector to target slot in local coordinates (`3`)
- Agent forward (`3`) and right (`3`) orientation vectors

### Action Space (3 continuous actions)
Handled in `AutoParkAgent.OnActionReceived` and applied via `CarController`:
- `vectorAction[0]`: Steering angle (`[-1, 1]`)
- `vectorAction[1]`: Acceleration / motor torque (`[-1, 1]`)
- `vectorAction[2]`: Brake torque (engaged when `> 0.8`)

Manual keyboard testing is also supported via `Heuristic` (`Horizontal`, `Vertical`, `Jump`).

### Reward Design
- **Step shaping**: `+0.001 * dot(dirToTarget, velocity)` to encourage moving toward the target slot
- **Collision penalty**: `-0.01` and immediate episode termination on hitting `barrier`, `car`, or `tree`
- **Parking success (`JackpotReward`)**: `0.2 + bonus`, where `bonus` scales up to `0.8 * |alignment|` based on vehicle-to-slot heading alignment

### Episode Randomization
On each episode reset (`SimulationManager`):
- `10` to `18` parking slots are randomly filled with parked vehicle prefabs.
- The agent spawns at a randomized position and heading (either at the lot entrance or near an open slot).
