# Awesome-Multi-Sensor-Data-Fusion

![Awesome Multi-Sensor Data Fusion Banner](./assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a><a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

## Top Multi-Sensor Data Fusion Ecosystem 🚀

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on LiDAR-Camera-Radar-IMU Fusion, Extrinsic Calibration, SLAM & Autonomous Perception*  

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms / proprietary hardware-software ecosystems** and **open-source projects** for **Multi-Sensor Data Fusion**. These systems synchronize, calibrate, and fuse heterogeneous streams from LiDAR, RGB/thermal cameras, 4D imaging radar, IMU, and GNSS/RTK to build unified 3D environmental models, state estimation, and real-time perception for autonomous vehicles, robotics, defense, and geospatial mapping.

**Examples** include Palantir Sensor Fusion, Anduril Lattice, Applied Intuition, Apex.AI, Tangram Vision, Scale AI, Hesai, Ouster, Hexagon, and Trimble (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for ROS/ROS 2 sensor fusion, tightly-coupled LiDAR-Visual-Inertial SLAM (LIO/LVIO), Extended Kalman Filter (EKF) state estimation, multi-modal 3D object detection, and extrinsic camera-LiDAR-IMU calibration — ideal for robotics engineers, perception researchers, and autonomy developers building transparent, vendor-independent fusion stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Sector Overview & Market Dynamics 📊

The **multi-sensor data fusion market** is estimated at **$8.2B–$12B globally (2024)** and projected to reach **$25B+ by 2030** (CAGR ~20%), driven by L2+/L3 autonomous driving, robotics, defense C2 systems, and smart infrastructure. The sector is **moderately concentrated** at the top: a handful of defense primes (Palantir, Anduril) and automotive platforms (Applied Intuition, Apex.AI) capture disproportionate revenue, while the perception/data-engine layer (Scale AI, Tangram Vision) and sensor OEMs (Hesai, Ouster, Hexagon, Trimble) operate in a more fragmented, competitive landscape. No single "winner-take-all" dynamic exists yet — interoperability standards (ROS 2, OpenXC, VSS) and multi-vendor stacks keep the market open.

---

## SaaS/Hosted Platforms 🏢

| Rank | Company | Product | Description | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation/Revenue) |
|------|---------|---------|-------------|------------------------|-------------------|----------------------------------|
| 1 | **Palantir** | [Sensor Fusion (Edge AI)](https://www.palantir.com/offerings/edge-ai/) | AI orchestration and tactical sensor fusion engine ingesting real-time electro-optical, infrared, radar, acoustic, and satellite telemetry at the edge. | Custom enterprise contracts; ~$1M+/yr minimum | No free tier; 30-day POC with limited sensor streams | **$54B market cap** (NYSE: PLTR, 2024) |
| 2 | **Anduril** | [Lattice](https://www.anduril.com/) | Sensor-agnostic autonomous command-and-control OS fusing multi-domain radar, EO/IR, RF, and unmanned platform feeds into a single operational picture. | Custom DoD/defense contracts; ~$500K+/yr | No free tier; gov't eval programs only | **$14B valuation** (Series F, 2024) |
| 3 | **Applied Intuition** | [Simulation & Perception](https://appliedintuition.com) | End-to-end ADAS/AV simulation, synthetic multi-sensor generation, and perception validation suite. | ~$200K–$500K/yr per seat (enterprise) | 14-day trial with 5 scenarios, 10 sensors max | **$6B valuation** (Series E, 2024) |
| 4 | **Apex.AI** | [Apex.OS](https://apex.ai) | Safety-certified, real-time meta-OS and middleware enabling deterministic multi-sensor fusion pipelines in mobility and robotics. | ~$50K–$150K/yr per vehicle/platform | 30-day eval with ROS 2 nodes, no certification artifacts | **$1.1B valuation** (Series B, 2023) |
| 5 | **Scale AI** | [Data Engine](https://scale.com) | Multi-modal sensor fusion data engine providing 3D point-cloud and camera frame annotation, curation, and foundation model evaluation. | Pay-per-task: ~$0.10–$0.50/frame (LiDAR), $0.02–$0.08/frame (camera); $5K min/mo | Free tier: 1,000 frames/mo (LiDAR+camera), basic QA tools | **$13.8B valuation** (Series F, 2024) |
| 6 | **Tangram Vision** | [Calibration Platform](https://tangramvision.com) | Automated multi-sensor calibration, synchronization, and runtime sensor health monitoring for LiDAR, camera, and IMU arrays. | ~$2K–$10K/mo per sensor fleet (SaaS) | Free tier: 3 sensors, 10 calibrations/mo, community support | **~$100M+ valuation** (Series A, 2022) |
| 7 | **Hesai** | [Perception SDK](https://hesaitech.com) | High-resolution solid-state & mechanical LiDAR hardware + perception SDKs engineered for multi-sensor automotive/robotics integration. | SDK bundled with hardware; dev kits ~$3K–$15K | Free SDK eval with Hesai hardware (90 days), no cloud features | **$2.5B market cap** (NASDAQ: HSAI, 2024) |
| 8 | **Ouster** | [Gemini / BlueCity](https://ouster.com) | Digital LiDAR sensors and perception platforms fusing 3D point clouds with intelligent spatial analytics. | BlueCity: ~$50K–$200K/yr per intersection; Gemini: per-device license | 30-day trial with 1 sensor, limited analytics | **$1.2B market cap** (NYSE: OUST, 2024) |
| 9 | **Hexagon** | [Autonomy & Positioning](https://hexagon.com) | Reality capture, GNSS/INS positioning, and autonomous sensor fusion ecosystems spanning geospatial surveying, mining, and mobility. | Custom enterprise; ~$100K+/yr per deployment | No free tier; 60-day eval for qualified partners | **$32B market cap** (OMX: HEXA B, 2024) |
| 10 | **Trimble** | [Autonomous Positioning](https://trimble.com) | Precision GNSS, inertial navigation, and 3D laser scanning sensor fusion for construction, agriculture, and autonomous positioning. | Per-system licensing; ~$50K–$200K/yr | 30-day trial with hardware loaner (qualified only) | **$14B market cap** (NASDAQ: TRMB, 2024) |

> **Note on Pricing**: Most SaaS/platforms in this space operate on custom enterprise contracts. "Starting Tier" reflects the minimum annual commitment or per-unit cost publicly disclosed or reported by customers. Prices vary significantly by volume, certification level (ISO 26262 ASIL), and support tier.

> **Note on Free Tiers**: Defense/automotive-grade platforms rarely offer perpetual free tiers. "Free Tier / Trial" reflects the most generous evaluation offering available (time-boxed trials, limited sensor counts, or frame quotas).

---

## Open-Source GitHub Projects 🌟

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| GitHub_Stars | Project | Description | Language | License |
|-------|---------|-------------|----------|---------|
| [![ApolloAuto/apollo stars](https://img.shields.io/github/stars/ApolloAuto/apollo?style=social&label=Stars&color=white)](https://github.com/ApolloAuto/apollo/stargazers) | **[Apollo](https://github.com/ApolloAuto/apollo)** | Baidu's production-grade open autonomous driving platform with multi-sensor perception fusion, calibration tools, and HD map localization. | C++ / Python | Apache-2.0 |
| [![autowarefoundation/autoware stars](https://img.shields.io/github/stars/autowarefoundation/autoware?style=social&label=Stars&color=white)](https://github.com/autowarefoundation/autoware/stargazers) | **[Autoware](https://github.com/autowarefoundation/autoware)** | Leading ROS 2 open-source autonomous driving stack featuring LiDAR-camera-radar perception fusion, NDT localization, and 3D object tracking. | C++ / Python | Apache-2.0 |
| [![open-mmlab/mmdetection3d stars](https://img.shields.io/github/stars/open-mmlab/mmdetection3d?style=social&label=Stars&color=white)](https://github.com/open-mmlab/mmdetection3d/stargazers) | **[MMDetection3D](https://github.com/open-mmlab/mmdetection3d)** | OpenMMLab's next-generation toolbox supporting multi-modal 3D object detection architectures including BEVFusion, PointPainting, and MVX-Net. | Python | Apache-2.0 |
| [![ethz-asl/kalibr stars](https://img.shields.io/github/stars/ethz-asl/kalibr?style=social&label=Stars&color=white)](https://github.com/ethz-asl/kalibr/stargazers) | **[Kalibr](https://github.com/ethz-asl/kalibr)** | Industry-standard visual-inertial calibration toolbox for multi-camera intrinsic/extrinsic and camera-IMU spatiotemporal calibration. | C++ / Python | BSD-3-Clause |
| [![mit-han-lab/bevfusion stars](https://img.shields.io/github/stars/mit-han-lab/bevfusion?style=social&label=Stars&color=white)](https://github.com/mit-han-lab/bevfusion/stargazers) | **[BEVFusion](https://github.com/mit-han-lab/bevfusion)** | Multi-task, multi-sensor fusion framework unifying camera and LiDAR features in a shared Bird's-Eye-View (BEV) representation space. | Python | MIT |
| [![borglab/gtsam stars](https://img.shields.io/github/stars/borglab/gtsam?style=social&label=Stars&color=white)](https://github.com/borglab/gtsam/stargazers) | **[GTSAM](https://github.com/borglab/gtsam)** | C++ factor-graph smoothing and mapping library powering modern tightly-coupled LiDAR-inertial, visual-inertial, and GNSS sensor fusion. | C++ | BSD-3-Clause |
| [![TixiaoShan/LIO-SAM stars](https://img.shields.io/github/stars/TixiaoShan/LIO-SAM?style=social&label=Stars&color=white)](https://github.com/TixiaoShan/LIO-SAM/stargazers) | **[LIO-SAM](https://github.com/TixiaoShan/LIO-SAM)** | Tightly-coupled LiDAR-inertial odometry and mapping framework built on factor graphs for real-time 6-DOF trajectory estimation. | C++ | BSD-3-Clause |
| [![hku-mars/R3LIVE stars](https://img.shields.io/github/stars/hku-mars/R3LIVE?style=social&label=Stars&color=white)](https://github.com/hku-mars/R3LIVE/stargazers) | **[R3LIVE](https://github.com/hku-mars/R3LIVE)** | Real-time LiDAR-Inertial-Visual sensor fusion framework reconstructing dense RGB-colored 3D point clouds via error-state iterated Kalman filtering. | C++ | MIT |
| [![cra-ros-pkg/robot_localization stars](https://img.shields.io/github/stars/cra-ros-pkg/robot_localization?style=social&label=Stars&color=white)](https://github.com/cra-ros-pkg/robot_localization/stargazers) | **[robot_localization](https://github.com/cra-ros-pkg/robot_localization)** | Standard ROS/ROS 2 nonlinear state estimation package fusing arbitrary numbers of IMUs, GPS/GNSS, and odometry sources via EKF and UKF. | C++ | BSD-3-Clause |
| [![sjtuyinjie/Ultra-Fusion stars](https://img.shields.io/github/stars/sjtuyinjie/Ultra-Fusion?style=social&label=Stars&color=white)](https://github.com/sjtuyinjie/Ultra-Fusion/stargazers) | **[Ultra-Fusion](https://github.com/sjtuyinjie/Ultra-Fusion)** | Resilient tightly-coupled multi-sensor SLAM framework (WIO, VIO, LIO, LVIO) engineered to handle sensor degradation and extrinsic perturbations. | C++ | MIT |
| [![rpng/MINS stars](https://img.shields.io/github/stars/rpng/MINS?style=social&label=Stars&color=white)](https://github.com/rpng/MINS/stargazers) | **[MINS](https://github.com/rpng/MINS)** | Multisensor-aided Inertial Navigation System fusing IMU, camera, LiDAR, GNSS, and wheel encoders with online spatiotemporal calibration. | C++ | MIT |
| [![ika-rwth-aachen/ros2_calib stars](https://img.shields.io/github/stars/ika-rwth-aachen/ros2_calib?style=social&label=Stars&color=white)](https://github.com/ika-rwth-aachen/ros2_calib/stargazers) | **[ros2_calib](https://github.com/ika-rwth-aachen/ros2_calib)** | Interactive node-graph GUI tool for LiDAR-to-Camera and LiDAR-to-LiDAR extrinsic calibration directly from ROS 2 `.mcap` rosbags. | C++ / Python | MIT |
| [![TUMFTM/Multi_LiCa stars](https://img.shields.io/github/stars/TUMFTM/Multi_LiCa?style=social&label=Stars&color=white)](https://github.com/TUMFTM/Multi_LiCa/stargazers) | **[Multi_LiCa](https://github.com/TUMFTM/Multi_LiCa)** | Automated multi-LiDAR-to-LiDAR extrinsic calibration pipeline for ROS 2 leveraging GICP and RANSAC registration. | C++ | MIT |
| [![FraunhoferIOSB/multisensor_calibration stars](https://img.shields.io/github/stars/FraunhoferIOSB/multisensor_calibration?style=social&label=Stars&color=white)](https://github.com/FraunhoferIOSB/multisensor_calibration/stargazers) | **[multisensor_calibration](https://github.com/FraunhoferIOSB/multisensor_calibration)** | Universal target-based extrinsic calibration toolbox supporting Camera-LiDAR, LiDAR-LiDAR, and LiDAR-Vehicle alignment in ROS 1 and ROS 2. | C++ | BSD-3-Clause |
| [![foxglove/studio stars](https://img.shields.io/github/stars/foxglove/studio?style=social&label=Stars&color=white)](https://github.com/foxglove/studio/stargazers) | **[Foxglove](https://github.com/foxglove/studio)** | Open-source multimodal robotics visualization and debugging platform for inspecting synchronized 3D LiDAR point clouds, camera feeds, and TF trees. | TypeScript / Rust | MPL-2.0 |

### Additional Strong Open-Source Options 🔧

| GitHub_Stars | Project | Description |
|-------|---------|-------------|
| [![TurtleZhong/LVIO-SAM stars](https://img.shields.io/github/stars/TurtleZhong/LVIO-SAM?style=social&label=Stars&color=white)](https://github.com/TurtleZhong/LVIO-SAM/stargazers) | **[LVIO-SAM](https://github.com/TurtleZhong/LVIO-SAM)** | Smoothing-and-mapping odometry fusing LiDAR, stereo cameras, and IMU. |
| [![CDonosoK/ros2_camera_lidar_fusion stars](https://img.shields.io/github/stars/CDonosoK/ros2_camera_lidar_fusion?style=social&label=Stars&color=white)](https://github.com/CDonosoK/ros2_camera_lidar_fusion/stargazers) | **[ros2_camera_lidar_fusion](https://github.com/CDonosoK/ros2_camera_lidar_fusion)** | Dockerized ROS 2 intrinsic/extrinsic camera-LiDAR projection and fusion. |
| [![Radar-Camera-Fusion/Awesome-Radar-Camera-Fusion stars](https://img.shields.io/github/stars/Radar-Camera-Fusion/Awesome-Radar-Camera-Fusion?style=social&label=Stars&color=white)](https://github.com/Radar-Camera-Fusion/Awesome-Radar-Camera-Fusion/stargazers) | **[Awesome-Radar-Camera-Fusion](https://github.com/Radar-Camera-Fusion/Awesome-Radar-Camera-Fusion)** | Curated radar-camera object detection and semantic segmentation implementations. |
| [![schoi355/multi_imu_fusion stars](https://img.shields.io/github/stars/schoi355/multi_imu_fusion?style=social&label=Stars&color=white)](https://github.com/schoi355/multi_imu_fusion/stargazers) | **[multi_imu_fusion](https://github.com/schoi355/multi_imu_fusion)** | Synthesizing virtual high-precision IMU streams from arrays of distributed MEMS IMUs. |
| [![isl-org/Open3D stars](https://img.shields.io/github/stars/isl-org/Open3D?style=social&label=Stars&color=white)](https://github.com/isl-org/Open3D/stargazers) | **[Open3D](https://github.com/isl-org/Open3D)** | High-performance C++/Python 3D point cloud registration, voxelization, and geometry processing. |

**Frameworks for building custom systems**: Combine **ROS 2** with **robot_localization**, **FAST-LIO2 / MINS**, **multisensor_calibration**, **MMDetection3D (BEVFusion)**, and **Foxglove** for a complete, deterministic multi-sensor fusion stack. 🛠️

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Multi-Sensor-Data-Fusion&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Multi-Sensor-Data-Fusion&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Multi-Sensor-Data-Fusion&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Multi-Sensor-Data-Fusion&type=date&legend=top-left)

---

## Support ☕

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this resource updated and maintained for the robotics, perception, and autonomy community. Thank you! 🙏

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-sensor fusion systems deployed in autonomous vehicles, aviation, or defense must comply with functional safety standards (ISO 26262, DO-178C, IEC 61508) and export control regulations.
- Self-hosted open-source fusion pipelines require deterministic hardware time synchronization (PTP/IEEE 1588, PPS) and rigorous extrinsic calibration validation.

---

**Made for robotics engineers, perception researchers, autonomy architects, and open-source builders.**  

Let's make multi-sensor data fusion more open, deterministic, and reproducible. 🚀
