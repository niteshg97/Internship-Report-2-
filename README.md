# 🤖 Kinova Gen3 Teleoperation & Learning-Based Control  
**TIH-iHub Drishti | IIT Jodhpur | July 2025**  

---

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)  
![Project](https://img.shields.io/badge/Project-Kinova%20Gen3%20Teleoperation-orange) 
![ROS2](https://img.shields.io/badge/ROS%202-Humble-blue) 
![Python](https://img.shields.io/badge/Python-3.10-yellow) 
![OpenCV](https://img.shields.io/badge/OpenCV-4.7-green)

---


## 🛰️ Overview
This project develops **multi-modal teleoperation and learning-based control** for the **Kinova Gen3 7-DOF robotic manipulator**.  
It integrates **joystick control**, **WebXR smartphone-based control**, **VR arm control**, and **Dockerized dataset collection** for **Learning from Demonstration (LfD)** and **Reinforcement Learning (RL)**.

> 🧾 **Full Internship Report (PDF)** is available in `docs/` — see **Full Report ** at the end of this README.

---

## 🧰 System Architecture

### ⚙️ Hardware Stack
| Component | Specification |
|-----------|---------------|
| **Manipulator** | Kinova Gen3 (7-DOF) + Robotiq 2F-85 gripper |
| **VR Headset** | Meta Quest 2 |
| **Vision Sensor** | OAK-D Pro stereo depth camera (60fps) |
| **Compute** | Ubuntu 20.04 + ROS2 Humble |
| **Networking** | WebRTC/WebSockets for VR streaming |

### 🧩 Software Stack
- **Middleware:** ROS 2 Humble + ros2_control  
- **Kinematics:** Custom DIK solver + Optimization-based IK  
- **Vision:** OpenCV 4.7, ARCore for smartphone pose estimation  
- **Containerization:** Docker for dataset collection  
- **Data Formats:** HDF5 for RL dataset storage  

---

## ⚙️ Technical Workflow

### 1️⃣ Forward Kinematics
DH-parameter-based transformation:
```
T0^n(q) = Π[i=1 to n] T(i-1)^i(θi, di, ai, αi)
```

### 2️⃣ Inverse Kinematics
Optimization-based IK:
```
min_q ||x(q) - x_ref||^2 + λ ||q̇||^2
```
Differential IK for end-effector control:
```
Δθ = J† · Δx
```
Where:
- `J†` — pseudo-inverse of Jacobian `J`  
- `Δx` — desired end-effector displacement

### 3️⃣ Dynamics
```
M(q)q̈ + C(q, q̇)q̇ + g(q) = τ
```

---

## 🕹️ Teleoperation Modes

### **Joystick Control**
- **Joint Control** — Maps joystick axes to joint angles.
- **End-Effector Control** — Uses DIK for Cartesian motion.

### **Web App Control (WebXR)**
- **6-DOF pose estimation** via ARCore.
- **Pose filtering:** thresholding, exponential smoothing, deadband, velocity caps.
- **Kinematics:** Real-time DIK using `mink` library.

### **VR Arm Control**
- Meta Quest 2 + OAK-D Pro for immersive teleoperation.
- Sub-50 ms latency streaming.
- Modes:
  1. Camera Testing Mode  
  2. VR Control Mode  
  3. Recording Mode (multi-modal sync for RL)

---

---

### 🧭 Web App Interface for Real-Time End-Effector Control

<img width="500" height="800" alt="Screenshot 2025-08-09 at 7 42 53 PM" src="https://github.com/user-attachments/assets/b7be34ab-6527-41f5-a1fb-797f4e34a7c2" />

<img width="337" height="522" alt="Screenshot 2025-08-09 at 7 43 08 PM" src="https://github.com/user-attachments/assets/3d8a2add-49cb-4e03-b43e-15385b0e3789" />


---



## 🛡 Safety & Precision Enhancements
- **Multi-layer safety pipeline:** workspace limits, velocity limits, collision detection.
- **Optimization-based joint mapping:**  
```
1: target_pose ← transformVRToRobot(vr_pose)
2: optimal_joints ← optimizeIK(target_pose, current_joints)
3: safe_commands ← enforceJointLimits(trajectory_smooth(optimal_joints))
```

---

## 📦 Dataset Collection Framework
- **Dockerized ROS2 environment** for reproducible data capture.
- **Multi-modal synchronization** of:
  - Joint states
  - RGB-D stereo feeds
  - Force/torque sensor data
  - VR controller poses
- **Episode storage** in compressed HDF5 format with metadata indexing.

---
## 🎤 Conference Presentation — AIR 2025
We presented this work at **Advances in Robotics (AIR) 2025**, the 7th International Conference of the Robotics Society.  

### 📸 Presentation Images
<img width="350" height="500" alt="image" src="https://github.com/user-attachments/assets/1a048a9b-3596-4c39-918f-f9c47043e017" />

Me and my team presenting our work at AIR 2025.


---

## 🎥 Live Demonstration Video
[![Demo Video](figures/demo_thumbnail.jpg)](https://www.youtube.com/watch?v=YOUR_VIDEO_ID) 


https://github.com/user-attachments/assets/498c17ef-4c51-4a11-91f6-73e737634cdc


---

## 🧾 Proposal Report
[📥 Download Internship Report (2) (PDF)](https://drive.google.com/file/d/1YieuR_Db4jGT74_50nm9J-envAUBwatc/view?usp=drive_link)

---



