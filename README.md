# SpeedyBee Bee35 PX4 Gazebo Sim model

Bee35 is a compact, guarded Quad X model for PX4 v1.16.0 and Gazebo Sim (GZ), rather than Gazebo Classic. The antenna and orange marker define the vehicle front as `+X` in the Gazebo FLU frame.

## Contents

```
models/bee35/             SDF model, guard and propeller meshes
worlds/bee35_preview.sdf  Standalone visual and physics preview
worlds/bee35.sdf          PX4 SITL world with the Gazebo Sensors system
px4/airframes/            PX4 v1.16 airframe script and CMake registration patch
```

## Model definition

- Quad X motor centres: `(+/-0.054093, +/-0.054093) m`, 153 mm diagonal span.
- Four integral guards: 105 mm outer diameter, 93 mm inner diameter, 10 mm height.
- Simplified three-blade HQD90-3 propellers: 90 mm disc diameter.
- A provisional rigid `100 x 35 x 30 mm` battery envelope is mounted above the top plate.
- Measured all-up mass: `0.6187 kg`.
- Each measured motor plus propeller assembly: `0.0192 kg`; the residual base link mass is `0.5419 kg`.
- The present aggregate inertia target is provisional: `Ixx=Iyy=0.0030`, `Izz=0.0050 kg*m^2`.

The resulting SDF centre of mass is approximately `3.23 mm` above the model origin. Rotor local inertia, motor thrust constant, reaction torque constant, drag, and motor time constants are explicitly provisional. The `2400 KV` motor rating is not used to claim an exact thrust constant.

## Build process

The model was created as a new v1.16 GZ model, using `x500` only as an interface reference for the four motor plugins, PX4 sensor names, and actuator ordering. The Bee35 geometry is independent: one dynamic `base_link` contains the central plates, battery, arms, motor housings, four guard visuals, and low-cost guard collision boxes. The four rotor links carry the propeller visuals and the measured motor-plus-propeller masses.

The model front is the antenna/orange-marker direction, `+X` in Gazebo FLU. PX4's FRD control-allocation coordinates are configured separately in `4022_gz_bee35`.

Both Bee35 worlds explicitly load `Physics`, `Contact`, `UserCommands`, `SceneBroadcaster`, and the required sensor systems. This is required because an earlier world definition omitted `gz-sim-physics-system`; that omission made the model remain at its spawn pose even though the SDF declared it non-static. The standalone preview now falls from its initial height to the ground under gravity.

## Parameter sources

### Measured inputs

| Item | Value |
| --- | ---: |
| Aircraft without battery | 305.0 g |
| 4S 3300 mAh battery | 313.7 g |
| All-up mass | 618.7 g |
| One motor plus HQD90-3 propeller | 19.2 g |
| Diagonal motor span | 153 mm |
| Guard OD / ID / height | 105 / 93 / 10 mm |

The measured single-motor static thrust data at approximately 15.9--16.1 V is:

| PX4 normalized output | Thrust (gf) | Thrust (N, approx.) |
| ---: | ---: | ---: |
| 0.10 | 27 | 0.265 |
| 0.20 | 70 | 0.686 |
| 0.30 | 124 | 1.216 |
| 0.40 | 170 | 1.667 |
| 0.50 | 210--217 | 2.06--2.13 |
| 0.60 | 260 | 2.550 |
| 0.70 | 300 | 2.942 |
| 0.80 | 342 | 3.354 |

For `0.6187 kg`, level hover needs about `6.07 N` total, or `1.517 N` per motor. The measured curve gives a target normalized hover output near `0.375`; the airframe starts with `MPC_THR_HOVER=0.38`.

### Deliberate provisional values

| Parameter | Current value | Reason |
| --- | ---: | --- |
| Aggregate inertia | `0.0030, 0.0030, 0.0050 kg*m^2` | Engineering estimate; no bifilar/pendulum measurement yet. |
| Motor model `maxRotVelocity` | `1000 rad/s` | GZ model operating range, not a measured loaded RPM. |
| Motor model `motorConstant` | `6.78e-6` | GZ-effective hover calibration value, not derived from KV. |
| Reaction torque, drag, rolling moment | SDF values | PX4/x500-compatible initial estimates; not measured. |
| Motor time constants | `0.0125 / 0.025 s` | Initial estimate; requires RPM step-response data. |

`2400 KV` is a no-load speed constant. At 16 V it suggests roughly 38,400 no-load RPM, but it cannot determine loaded RPM, propeller thrust constant, or reaction torque. Do not replace the GZ parameters from KV alone.

## Static preview

From the root of a PX4 v1.16.0 checkout after copying this repository's `models` and `worlds` contents into `Tools/simulation/gz/`:

```sh
GZ_SIM_RESOURCE_PATH=$PWD/Tools/simulation/gz/models \
  gz sim -r Tools/simulation/gz/worlds/bee35_preview.sdf
```

The preview uses low-cost primitive collisions. Propellers have visuals only, while each guard remains part of the single `base_link` rather than becoming many rigid bodies.

## PX4 v1.16 SITL integration

Copy the model and worlds:

```sh
cp -R models/bee35 PX4-Autopilot/Tools/simulation/gz/models/
cp worlds/bee35.sdf worlds/bee35_preview.sdf PX4-Autopilot/Tools/simulation/gz/worlds/
```

Install the airframe script and apply its CMake registration patch:

```sh
cp px4/airframes/4022_gz_bee35 \
  PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes/
cd PX4-Autopilot
git apply ../bee35-px4-gz/px4/airframes/CMakeLists.txt.patch
ninja -C build/px4_sitl_default ROMFS/romfs_copy.stamp
```

Start the model with the Bee35 world:

```sh
PX4_SYS_AUTOSTART=4022 PX4_SIM_MODEL=gz_bee35 PX4_GZ_WORLD=bee35 \
  ./build/px4_sitl_default/bin/px4 -i 0
```

The airframe provides four actuator functions, 150--1000 Gazebo ESC limits, motor geometry, and an initial `MPC_THR_HOVER=0.38`. It is intended for initial SITL only; tune propulsion from RPM/thrust/torque data before flight-control validation.

## Validation performed

The model and both worlds were checked with `gz sdf --check`. `gz sdf --inertial-stats` reported `0.6187 kg`, a `z=0.00322741 m` centre of mass, and aggregate inertia of `0.0030`, `0.0030`, and approximately `0.0050 kg*m^2`.

Physics and flight checks actually performed:

```sh
GZ_SIM_RESOURCE_PATH=$PWD/Tools/simulation/gz/models \
  gz sim -r -s Tools/simulation/gz/worlds/bee35_preview.sdf

PX4_SYS_AUTOSTART=4022 PX4_SIM_MODEL=gz_bee35 PX4_GZ_WORLD=bee35 \
  PX4_GZ_MODEL_POSE=0,0,0.10 ./build/px4_sitl_default/bin/px4 -i 0

build/px4_sitl_default/bin/px4-commander takeoff
```

The preview's Gazebo true pose settled at approximately `z=0.010 m` on the ground, confirming gravity and collision. In SITL, `commander takeoff` armed the vehicle and reached a Gazebo true pose of `z=0.944 m`; PX4 reported local NED `z=-0.914 m`. This confirms real GZ physics and an approximately 1 m automatic takeoff, rather than a spawned pose.

## Remaining work

- Log or measure loaded motor RPM at several output levels, then fit `motorConstant` and `maxRotVelocity` to the thrust data instead of using a GZ-effective hover value.
- Measure the four motor directions on the real vehicle and validate yaw response and motor numbering against the physical wiring.
- Measure CG height and inertia, preferably with a bifilar/pendulum method.
- Use real flight logs to tune motor dynamics, thrust curve, reaction torque, aerodynamic drag, and attitude/position control response.
- Validate step roll, pitch, yaw, climb, descent, and wind response before treating the model as representative of real flight dynamics.

## License

This repository contains project-specific SDF, OBJ, and PX4 integration files. Add the license appropriate to the project before redistribution.
