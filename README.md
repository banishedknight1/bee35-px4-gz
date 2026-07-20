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

## License

This repository contains project-specific SDF, OBJ, and PX4 integration files. Add the license appropriate to the project before redistribution.
