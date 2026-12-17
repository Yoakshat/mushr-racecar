# Autonomous Racecar (MuSHR)

A 1/10-scale car that localizes itself on a map, plans a route through a series of waypoints and drives it on its own. Built by Team Batman for UW CSE 478 (Autonomous Robotics) on the [MuSHR](https://mushr.io) platform.

![The car's path around the final circuit](docs/circuit.png)

*The final demo circuit, visualized in RViz.*

## How it works

| Stage | What it does | Code |
|---|---|---|
| Localization | Particle filter with a kinematic motion model and a LiDAR sensor model | [`localization/`](localization/src/localization) |
| Planning | Sampled roadmap with Dubins curves, searched with A* / Lazy A*, then shortcut | [`planning/`](planning/src/planning) |
| Control | PID, Pure Pursuit and Model Predictive Control path followers | [`control/`](control/src/control) |

## Results

- The car completed the multi-waypoint final circuit using the particle filter, planner and MPC together.
- MPC followed the circuit more closely than PID.
- On a test map (800 vertices, connection radius 100), Lazy A* found the same shortest path as A* in 0.46 s instead of 3.25 s.
- Running the car faster meant retuning MPC (fewer sampled trajectories, shorter horizon) so it could keep up.

![A planned route through the CSE2 building](docs/planning.png)

*A planned route through UW's CSE2 building.*

Tuning notes and plots: [localization](localization/writeup/README.md), [control](control/writeup/README.md), [planning](planning/writeup/README.md), [final](final/writeup/README.md).

## Running it

Built on ROS Noetic. Place this repo in a catkin workspace's `src` directory, overlaid on a workspace with the MuSHR dependencies listed in [`.gitlab/.rosinstall`](.gitlab/.rosinstall).

```bash
catkin build
catkin test
roslaunch planning planner_sim.launch
```

## Credits

The project framework, tests and maps come from the UW CSE 478 teaching staff and the MuSHR project.
