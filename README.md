# Hi, I'm Harsh Chhajed 👋

**Robotics Engineer** · controls, manipulation, teleoperation · M.S. Robotics Engineering, WPI (2026)

> "Innovating at the intersection of robotics, perception, and machine learning to solve real-world challenges."

**Open to early-career robotics roles** (controls, manipulation, teleoperation, autonomy). Based in Massachusetts, open to relocation.

[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://harshkchhajed.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harshkchhajed)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=kpGxf4kAAAAJ&hl=en)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chhajedharshkamlesh@gmail.com)

## What I build

- **ARBot** ([site](https://cake.wpi.edu/arbot-website/) · [code](https://github.com/cake-lab/ARBot)): a ROS 2 real-time teleoperation-and-replay framework driving a 6-DoF PiPER arm with a position-based QP + damped-least-squares IK controller. In the version published at ACM MMSys 2026 (ARBot v1): **5.0 mm** median tracking error and **19.5 ms** median end-to-end latency in phone mode, plus a released 132-trajectory human-motion dataset.
- **Agentic AI Pick-and-Place** ([code](https://github.com/harshkchhajed/piper-agentic-manipulation)): Claude Code drives a PiPER 6-DoF arm from plain-English commands and one uncalibrated webcam. It fits the camera model from the arm's own fingertip positions (0.35 px RMS), senses contact from joint effort, and every motion is plan-checked and operator-approved. Sorted 4 of 5 objects in a 30-minute test, with no hardware damage in 26 grasp attempts.
- **robot-doctor** ([code](https://github.com/harshkchhajed/robot-doctor)): a pure-Python tool that reads ROS 2 bag files (`mcap` or `sqlite3`) and reports findings such as low controller rates, each backed by evidence from the bag. No ROS install needed.
- **RoboFusion** ([code](https://github.com/harshkchhajed/RoboFusion)): an IMU + vision sensor-fusion stack teleoperating a 4-DOF OpenManipulator-X arm, raising gesture-recognition accuracy from 80% to 95%.
- **Chance-Constrained RRT** ([code](https://github.com/harshkchhajed/MotionPlanningProjects/tree/main/FinalProject/code)): sampling-based motion planning under uncertainty, integrated with OMPL in C++, improving success rate by 20% and cutting planning time by 33% versus RRT and RRT*.

## Experience

- **Research Engineer, Worcester Polytechnic Institute**: building a ROS 2 mobile-manipulator test bed for AR evaluation (100 Hz IK and safety command loop on the real arm, 500 Hz `ros2_control` in the Gazebo twin, custom IK, synchronized multi-camera rig, Gazebo/RViz2 digital twin).
- **Research Assistant, Worcester Polytechnic Institute**: created ARBot (above) and validated it in an 11-participant study.
- **Autonomous Mobile Robots Intern, Tangible Synthesis**: ESP32 data-logger and PID tuning on a 500 kg warehouse AMR.

## Tech

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-22314B?style=flat-square&logo=ros&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=flat-square&logo=raspberry-pi&logoColor=white)

ROS 2 (Humble), MoveIt 2, Nav2, OMPL, Gazebo, Isaac Sim, RealSense, OAK-D, ESP32, Linux.

## Publications

- [**ACM MMSys 2026**](https://dl.acm.org/doi/10.1145/3793853.3799807): *ARBot: A High-Fidelity Robotic Manipulator Teleoperation Framework for Human-Centered AR Evaluation*
- [**IEEE SEEDA 2024**](https://ieeexplore.ieee.org/document/10734617): *Gesture-Dependable Robotics ARM Movement: ROS and Machine Learning Perspective*
- [**IEEE GCITC 2023**](https://ieeexplore.ieee.org/document/10426431): *AI-Enhanced Quad-Wheeled Robot for Targeted Plant Disease Surveillance in Greenhouses*
- [**ADCIS SCRS 2023**](https://doi.org/10.56155/978-81-955020-2-8-40): *IoT System for Monitoring Sensors' Data using Arduino Mega-WIFI Firebase*

## Awards

- Dr. Glenn Yee Graduate Project Award, WPI (sole recipient, 2025)
- Make Your Robot Tick, 1st place ($2,500)
- ROBOFEST 3.0, top 17 of 150+ teams ($4,200)
