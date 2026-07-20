# SpeedyBee Bee35 geometry model

This is a PX4 v1.16 Gazebo Sim SDF 1.9 Bee35 model. The antenna and orange marker define the vehicle front as `+X`.

Geometry dimensions are in metres. Motor centres are at `(+-0.054093, +-0.054093)`, giving the requested 153 mm diagonal motor-to-motor span. The guard dimensions are 105 mm outer diameter, 93 mm inner diameter, and 10 mm height. The model includes Gazebo Sim sensors, four rotor joints, and Gazebo multicopter motor plugins for PX4 SITL.

Run the preview from the repository root:

```sh
GZ_SIM_RESOURCE_PATH=$PWD/Tools/simulation/gz/models gz sim -r Tools/simulation/gz/worlds/bee35_preview.sdf
```

The model includes a rigidly attached, provisional `100 x 35 x 30 mm` battery envelope above the top plate. The SDF mass is the measured all-up `0.6187 kg` (`305.0 g` airframe plus `313.7 g` battery): `0.5419 kg` is the residual base mass and each measured motor / propeller assembly is a separate `0.0192 kg` rotor link. The resulting model-frame centre of mass is `z = 3.23 mm`; a measured vertical centre of mass should replace this estimated distribution when available. The aggregate inertia target (`0.0030`, `0.0030`, `0.0050 kg*m^2`) comes from the handoff and remains provisional. Individual rotor inertias are also provisional.

The model has four rotor joints and Gazebo multicopter motor plugins for PX4 SITL. `motorConstant`, moment constant, drag coefficients, and motor time constants are provisional. The thrust constant is selected only to meet approximately `1.49 N` per motor at normalized output `0.38` with the configured 150--1000 simulator ESC range. It is not derived from the 2400 KV rating and must be replaced with RPM / torque measurements.
