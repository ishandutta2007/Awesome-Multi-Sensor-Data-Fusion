# Awesome-Multi-Sensor-Data-Fusion

# Top Multi-Sensor Data Fusion Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on LiDAR-Camera-Radar-IMU Fusion, Extrinsic Calibration, SLAM & Autonomous Perception*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary hardware-software ecosystems** and **open-source projects** for **Multi-Sensor Data Fusion**. These systems synchronize, calibrate, and fuse heterogeneous streams from LiDAR, RGB/thermal cameras, 4D imaging radar, IMU, and GNSS/RTK to build unified 3D environmental models, state estimation, and real-time perception for autonomous vehicles, robotics, defense, and geospatial mapping.

**Examples** include Palantir Sensor Fusion, Anduril Lattice, Applied Intuition, Apex.AI, Tangram Vision, Scale AI, Hesai, Ouster, Hexagon, and Trimble (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for ROS/ROS 2 sensor fusion, tightly-coupled LiDAR-Visual-Inertial SLAM (LIO/LVIO), Extended Kalman Filter (EKF) state estimation, multi-modal 3D object detection, and extrinsic camera-LiDAR-IMU calibration — ideal for robotics engineers, perception researchers, and autonomy developers building transparent, vendor-independent fusion stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Sensor Fusion (Edge AI)](https://www.palantir.com/offerings/edge-ai/)**  
  AI orchestration and tactical sensor fusion engine ingesting real-time electro-optical, infrared, radar, acoustic, and satellite telemetry at the edge.

- **[Anduril Lattice](https://www.anduril.com/)**  
  Sensor-agnostic autonomous command-and-control operating system fusing multi-domain radar, EO/IR, RF, and unmanned platform feeds into a single operational picture.

- **[Applied Intuition](https://appliedintuition.com)**  
  End-to-end ADAS and autonomous vehicle simulation, synthetic multi-sensor generation, and perception validation suite.

- **[Apex.AI](https://apex.ai)**  
  Safety-certified, real-time meta-operating system and middleware (Apex.OS) enabling deterministic multi-sensor fusion pipelines in mobility and robotics.

- **[Tangram Vision](https://tangramvision.com)**  
  Automated multi-sensor calibration, synchronization, and runtime sensor health monitoring platform for LiDAR, camera, and IMU arrays.

- **[Scale AI](https://scale.com)**  
  Multi-modal sensor fusion data engine providing 3D point-cloud and camera frame annotation, curation, and foundation model evaluation.

- **[Hesai](https://hesaitech.com)**  
  High-resolution solid-state and mechanical LiDAR hardware and perception SDKs engineered for multi-sensor automotive and robotics integration.

- **[Ouster](https://ouster.com)**  
  Digital LiDAR sensors and Ouster Gemini / BlueCity perception platforms fusing 3D point clouds with intelligent spatial analytics.

- **[Hexagon](https://hexagon.com)**  
  Reality capture, GNSS/INS positioning, and autonomous sensor fusion ecosystems spanning geospatial surveying, mining, and mobility.

- **[Trimble](https://trimble.com)**  
  Precision GNSS, inertial navigation, and 3D laser scanning sensor fusion solutions for construction, agriculture, and autonomous positioning.


## Open-Source GitHub Projects

- **[Autoware](https://github.com)**  
  Leading ROS 2 open-source autonomous driving stack featuring LiDAR-camera-radar perception fusion, NDT localization, and 3D object tracking.

- **[Apollo](https://github.com)**  
  Baidu's production-grade open autonomous driving platform with multi-sensor perception fusion, calibration tools, and HD map localization.

- **[robot_localization](https://github.com)**  
  Standard ROS/ROS 2 nonlinear state estimation package fusing arbitrary numbers of IMUs, GPS/GNSS, and odometry sources via EKF and UKF.

- **[GINS / GTSAM](https://github.com)**  
  C++ factor-graph smoothing and mapping library powering modern tightly-coupled LiDAR-inertial, visual-inertial, and GNSS sensor fusion.

- **[LIO-SAM](https://github.com)**  
  Tightly-coupled LiDAR-inertial odometry and mapping framework built on factor graphs for real-time 6-DOF trajectory estimation.

- **[FAST-LIO2](https://github.com)**  
  Computationally efficient, tightly-coupled LiDAR-inertial odometry package using an iterated Kalman filter and incremental kd-tree (`ikd-Tree`).

- **[R3LIVE](https://github.com)**  
  Real-time LiDAR-Inertial-Visual sensor fusion framework reconstructing dense RGB-colored 3D point clouds via error-state iterated Kalman filtering.

- **[MINS](https://github.com/rpng/MINS)**  
  Multisensor-aided Inertial Navigation System fusing IMU, camera, LiDAR, GNSS, and wheel encoders with online spatiotemporal calibration.

- **[Ultra-Fusion](https://github.com/sjtuyinjie/Ultra-Fusion)**  
  Resilient tightly-coupled multi-sensor SLAM framework (WIO, VIO, LIO, LVIO) engineered to handle sensor degradation and extrinsic perturbations.

- **[OpenVINS](https://github.com)**  
  Filter-based visual-inertial estimator (MSCKF) supporting multi-camera and IMU online extrinsic/intrinsic calibration.

- **[MMDetection3D](https://github.com)**  
  OpenMMLab's next-generation toolbox supporting multi-modal 3D object detection architectures including BEVFusion, PointPainting, and MVX-Net.

- **[BEVFusion](https://github.com)**  
  Multi-task, multi-sensor fusion framework unifying camera and LiDAR features in a shared Bird's-Eye-View (BEV) representation space.

- **[multisensor_calibration](https://github.com/FraunhoferIOSB/multisensor_calibration)**  
  Universal target-based extrinsic calibration toolbox supporting Camera-LiDAR, LiDAR-LiDAR, and LiDAR-Vehicle alignment in ROS 1 and ROS 2.

- **[ros2_calib](https://github.com/ika-rwth-aachen/ros2_calib)**  
  Interactive node-graph GUI tool for LiDAR-to-Camera and LiDAR-to-LiDAR extrinsic calibration directly from ROS 2 `.mcap` rosbags.

- **[Multi_LiCa](https://github.com/TUMFTM/Multi_LiCa)**  
  Automated multi-LiDAR-to-LiDAR extrinsic calibration pipeline for ROS 2 leveraging GICP and RANSAC registration.

- **[Kalibr](https://github.com)**  
  Industry-standard visual-inertial calibration toolbox for multi-camera intrinsic/extrinsic and camera-IMU spatiotemporal calibration.

- **[Foxglove](https://github.com)**  
  Open-source multimodal robotics visualization and debugging platform for inspecting synchronized 3D LiDAR point clouds, camera feeds, and TF trees.

### Additional Strong Open-Source Options

- **[LVIO-SAM](https://github.com/TurtleZhong/LVIO-SAM)** for smoothing-and-mapping odometry fusing LiDAR, stereo cameras, and IMU.
- **[ros2_camera_lidar_fusion](https://github.com/CDonosoK/ros2_camera_lidar_fusion)** for Dockerized ROS 2 intrinsic/extrinsic camera-LiDAR projection and fusion.
- **[Awesome-Radar-Camera-Fusion](https://github.com/Radar-Camera-Fusion/Awesome-Radar-Camera-Fusion)** for curated radar-camera object detection and semantic segmentation implementations.
- **[multi_imu_fusion](https://github.com/schoi355/multi_imu_fusion)** for synthesizing virtual high-precision IMU streams from arrays of distributed MEMS IMUs.
- **[Open3D](https://github.com)** for high-performance C++/Python 3D point cloud registration, voxelization, and geometry processing.

**Frameworks for building custom systems**: Combine **ROS 2** with **robot_localization**, **FAST-LIO2 / MINS**, **multisensor_calibration**, **MMDetection3D (BEVFusion)**, and **Foxglove** for a complete, deterministic multi-sensor fusion stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-sensor fusion systems deployed in autonomous vehicles, aviation, or defense must comply with functional safety standards (ISO 26262, DO-178C, IEC 61508) and export control regulations.
- Self-hosted open-source fusion pipelines require deterministic hardware time synchronization (PTP/IEEE 1588, PPS) and rigorous extrinsic calibration validation.

---

**Made for robotics engineers, perception researchers, autonomy architects, and open-source builders.**  
Let's make multi-sensor data fusion more open, deterministic, and reproducible.
