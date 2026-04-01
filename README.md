# Vision-Based Fuzzy Path Tracking for a Mobile Robot

This repository contains a ROS/Gazebo simulation project for **vision-based path tracking** using **OpenCV** and **fuzzy logic**. The system estimates path-following errors from camera images and uses them to generate steering and speed-adjustment commands for a mobile robot navigating straight and curved paths.

## Project Overview

The project combines three main parts:

1. **Vision pipeline** for detecting the path from the robot camera
2. **Error estimation** for extracting tracking-relevant geometry
3. **Fuzzy control** for steering correction and velocity scaling

From the image stream, the pipeline estimates:
- **lateral error**
- **heading error**
- **path curvature**

These signals are then used by the fuzzy controllers to:
- correct robot orientation
- adjust steering during path following
- reduce speed on tighter bends for safer motion

## My Contribution / Project Scope

This project is best described as a **research and simulation implementation** rather than a production robotics stack. The main work demonstrated in this repository includes:

- setting up the robot simulation workflow in **ROS Noetic** and **Gazebo**
- implementing **camera-based path detection** in **OpenCV**
- transforming image observations into path-related error signals
- connecting perception outputs to **fuzzy steering** and **velocity-scaling** logic
- testing robot behavior on straight and curved paths in simulation

## Technical Highlights

- ROS Noetic + Gazebo simulation environment
- OpenCV-based color/path segmentation
- centroid extraction across multiple image regions
- image-to-ground-plane transformation
- polynomial path fitting for curve estimation
- fuzzy steering controller
- fuzzy velocity scaling based on steering demand and bend severity

## Repository Structure

- `src/myrob/scripts/detect.py` - image processing, path feature extraction, and error estimation
- `src/myrob/scripts/fuzzy_steering.py` - fuzzy steering and velocity-scaling logic
- `src/myrob/scripts/velocity_command.py` - command generation for robot motion
- `src/myrob/launch/` - ROS launch files
- `src/myrob/worlds/` and `src/myrob/Maps/` - Gazebo environments
- `imgs/` - screenshots from calibration and simulation

## Environment

The Gazebo environment was created to support repeatable testing of the path-tracking behavior under different visual conditions.

<img src="imgs/env1.png" alt="simulation environment" width="500"/>

<img src="imgs/env2.png" alt="simulation environment with alternate lighting" width="500"/>

Different lighting conditions were used in simulation to make the vision pipeline less dependent on a single visual setup.

## Camera Calibration

The project uses camera calibration and geometric transformation to interpret the path from the robot camera more reliably inside the simulated world.

<img src="imgs/test1.png" alt="camera calibration example" width="500"/>

<img src="imgs/test4.png" alt="camera calibration example" width="500"/>

<img src="imgs/calib.png" alt="calibration output" width="500"/>

## Results

The project demonstrates a working simulation prototype for vision-guided path tracking:

- the robot detects the path from camera input
- path geometry is converted into tracking-relevant error terms
- fuzzy logic is used to steer and adapt speed along straight and curved sections

This repository should be presented as a **simulation-based robotics perception and control prototype**. It is a strong example of integrating computer vision with motion-control logic, though it is not yet packaged as a benchmarked or production-ready robotics system.

## Limitations

- simulation-focused rather than hardware-validated in this repository
- limited quantitative benchmarking included in the current version
- documentation can still be expanded with demo video, architecture diagram, and evaluation notes

## Suggested Portfolio Positioning

A good way to present this project on a CV or LinkedIn profile is:

**Vision-Based Fuzzy Path Tracking for a Mobile Robot**  
ROS/Gazebo + OpenCV prototype that estimates lateral error, heading error, and path curvature from camera input and uses fuzzy logic for steering correction and speed adaptation.

## Acknowledgments

The project was inspired by prior academic work on fuzzy path tracking for mobile robots. This repository focuses on the simulation, perception, and integration side of the implementation in ROS/Gazebo.
