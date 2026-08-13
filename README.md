# Automated Pick-and-Place Cell

A conveyor-fed robotic sorting cell developed with MATLAB, Simulink, and Stateflow. The controller coordinates detection, grasp, transfer, placement, return, and fault-recovery behavior on an integrated electromechanical test bench.

![Integrated pick-and-place cell](pick_place_cell_integrated_bench.png)

## What was developed

- Organized conveyor handling and robotic sorting as an explicit Stateflow state machine.
- Coordinated detection, grasp, transfer, sorting, and return states.
- Added missed-grasp and fault states to support controlled recovery.
- Integrated a conveyor, robot arm, motor-driver board, controller, sensors, power supply, and emergency stop.
- Validated nominal and recovery behavior on the physical system.

## Technology

- MATLAB
- Simulink
- Stateflow
- Motion control
- Sensors and actuator integration
- Fault logic and recovery sequencing

## Test evidence

![Working sorting prototype](pick_place_cell_sorting_test.png)

The available portfolio records successful operation across defined validation runs. The exact sample count and test conditions were not preserved in the available archive, so no percentage-based performance claim is made here.

## Publication status

This is a project-evidence repository. The original Simulink and Stateflow model files were not present in the available archive; the repository therefore documents the verified system and its control architecture without inventing missing source files.

## Measurements to add

Future documentation should include validation-trial count, cycle time, placement accuracy, and fault-recovery results.

## Links

- [Engineering portfolio](https://dewarajraparthi.info)
- [LinkedIn](https://www.linkedin.com/in/dewaraj-raparthi-163b38421)
