# PX4 SITL compatibility notes

Bee35 targets PX4 v1.16 Gazebo Sim. The stock `iris` airframe in this PX4 checkout is a Gazebo Classic model, so its Classic plugins and launch command are not compatible with this SDF.

## Matched PX4-GZ interfaces

- `base_link` sensor names match `GZBridge.cpp`: `imu_sensor`, `magnetometer_sensor`, `air_pressure_sensor`, and `navsat_sensor`.
- `bee35.sdf` explicitly loads `UserCommands`, `SceneBroadcaster`, `Imu`, `AirPressure`, `NavSat`, `Magnetometer`, and `Sensors`; PX4 can therefore discover the world and spawn the model without depending on host server configuration.
- Rotor order, turning direction, motor plugin, and PX4 control-allocation signs follow the v1.16 `gz_x500` convention.
- Each 19.2 g motor/propeller link has gravity enabled, matching the standard GZ multicopter rotor treatment. The four components are included in the 0.6187 kg all-up mass.

## Intentional Bee35 differences

- Geometry, motor spacing, battery envelope, measured mass, and aggregate inertia represent Bee35 rather than Iris.
- The model uses 90 mm three-blade propellers and protective ducts. Its low-cost collision intentionally excludes propeller collisions.
- The propulsion constant is a provisional hover fit and is not an Iris value or a conversion from the 2400 KV rating.

## Required calibration before flight-control comparison

1. Record command, RPM, thrust, and torque for each motor/propeller assembly.
2. Replace motor constant, moment constant, rotor drag, motor time constants, and local rotor inertia.
3. Verify motor numbering/direction with a restrained motor test before enabling autonomous flight.
4. Confirm an armed takeoff and a stable 1 m hover from ground level. Do not compare NMPC or real-airframe tracking against Iris until this check passes.
