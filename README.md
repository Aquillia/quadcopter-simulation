# Quadcopter Dynamics & Flight Simulation
An independent engineering project exploring the mathematical modelling, simulation and control of a quadcopter, from first principles.
Once completed, I plan to build the real thing using CAD and hardware.

## Project Overview
The aim is to derive the dynamics by hand, simulate them in Simulink, and
design a controller that meets the targets in [requirements.md](requirements.md).  
  
## A few conventions
**Axes:** right-handed; x forward, y left, z up.
**Rotation order:** roll, pitch, then yaw (body to inertial).

## Derivations
- [Phase 1](docs/Quadcopter_Phase_1_Derivations.pdf): frames, state vector, rotation matrix.  
- [Phase 2](docs/Quadcopter_Phase_2_Derivations.pdf): moments of inertia, thrust and reaction torques. 

These are my working notes, commentary included.


## Previous Projects
Previous project: [Autonomous maze robot](https://github.com/Aquillia/maze-robot), built with a micro:bit and three ultrasonic sensors.
