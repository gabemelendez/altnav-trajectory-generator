# AltNAV Trajectory Generator

MATLAB toolchain that generates ground-truth flight trajectories for testing
navigation filters in GNSS-denied conditions. Built during **Hack the Horizon 2026**
(Honeywell Aerospace × Carleton Engineering, Challenge #2: GPS-denied resilient
navigation), where our team's AltNAV system placed **1st of 16**.

These trajectories were the "answer key" for our simulation: they set the filter's
initial state, the GNSS-outage windows and the LTE tower placement, and every
error metric was computed against them.

## What it generates
Continuous 3D kinematic truth at **100 Hz in a NED frame**: position, velocity,
acceleration, attitude, and ideal accelerometer/gyro outputs on a rotating
WGS-84 Earth. Output is saved as `.mat` files and can be loaded as a Simulink bus.

**Airliner profiles**
- `airliner_YOW_YYZ_truth.mat`: ~51 min Ottawa → Toronto. Climbs to 25,000 ft, then cruise,
  holding pattern, approach, and two GNSS outages
- `airliner_climb_descent_truth.mat`: ~9.5 min climb/descent through the altitude
  band where LTE coverage fades

**UAV profiles**
- Straight-and-level (300 s)
- Orbit (~1.5 g, ~15°/s)
- Climbing turn (100 → 300 m)
- 2-hour Carleton mission: take-off, lawnmower search, return, landing, with a
  30-min GNSS-denied window

Every profile is checked against platform limits (speed, g-load, turn rate) and
gets automatic PASS/FAIL validation plots.

## Files
| File | Purpose |
|---|---|
| `nav_config.m` | Settings and platform limits |
| `fillet_path.m` | Rounds route corners into flyable turns |
| `make_traj.m` | Builds the trajectory (Navigation Toolbox `waypointTrajectory`) |
| `build_truth.m` | Computes full kinematic truth + ideal IMU signals |
| `generate_profiles.m` | Generates UAV profiles |
| `generate_airliner_profiles.m` | Generates airliner profiles |
| `plot_truth.m` | Validation plots + PASS/FAIL checks |
| `define_truth_bus.m` | Simulink bus definition |

## Getting started
Requires MATLAB with **Navigation Toolbox**.

    git clone https://github.com/gabemelendez/altnav-trajectory-generator.git

Run `generate_airliner_profiles.m` or `generate_profiles.m`. Results are saved as `.mat` files.

## Example output
<img width="1316" height="904" alt="hackhorizonmatlab2" src="https://github.com/user-attachments/assets/ef282b33-bf99-4988-af0e-d47e792a841d" />


## Scope
This repo covers truth trajectories only. Sensor noise, the ESKF estimator and the
integrity monitor were built by teammates and are not included.

## Team AltNAV (Team 14)
