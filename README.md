# Robot Gravity Compensation

Static gravity compensation of a non-planar 2R robot, modelled in MATLAB/Simulink with **Simscape Multibody**: the joint torques that keep the robot still in a given configuration, with additional masses on the links and on the end-effector.

> First assignment of the Robot Dynamics and Control course (2nd year, 2nd semester), MSc Robotics Engineering, University of Genoa.

## Content

The robot follows the Denavit-Hartenberg convention (links of 50 and 40 cm). For each case, the model computes the gravity compensation torques of both joints with respect to the base frame.

| Folder | Case |
|---|---|
| `A11_…` | Static gravity compensation, q = [60°, −30°] |
| `A12_…` | Additional mass on link 2, at 2/3 of its length, q = [45°, −45°] |
| `A13_…` | Additional mass on link 1, at 1/3 of its length, and a mass on the end-effector, q = [30°, −40°] |

`base_robot.slx` and `init_robot.m` are the starting model of the robot; `Assignment_1.pdf` contains the full assignment text with all the parameters.

## Usage

Requires MATLAB with Simulink and Simscape Multibody. For each case, run the `aXX_init_robot.m` script in its folder to load the parameters, then open and run the corresponding `.slx` model.
