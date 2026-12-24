# VantTEC USV - OpenLab 2026

<p align="center">
  <img src="https://img.shields.io/badge/Device-Raspberry%20Pi-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Language-C%2B%2B%2017-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Vision%20System-OpenCV-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Build-CMake-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Container-Docker-blue?style=for-the-badge">
</p>

---

## Overview

This repository contains the computer vision system developed for **VantTEC's USV (Unmanned Surface Vehicle) OpenLab 2026**. It uses **C++ and OpenCV** on a Raspberry Pi to detect objects in real-time camera frames, determine their position, and estimate distance.

The system runs inside a Docker container to keep the build and runtime dependencies consistent on the Raspberry Pi.

<p align="center">
  <img src="assets/object_detection.gif" alt="Raspberry Pi Camera Object Detection">
</p>

---

## Key Features

- Real-time camera capture and image processing with OpenCV.
- Color-based object detection and segmentation.
- Extraction of object position, area, and dimensions.
- Distance estimation from detected objects.
- Interactive color calibration.
- Containerized compilation and execution with Docker.

---

## Requirements

### Hardware

- Raspberry Pi.
- Camera available as a Linux video device.

### Software

- Raspberry Pi OS.
- Docker.
- Git.

The Docker image includes the dependencies required to build and run the project, including C++17, CMake, and OpenCV.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/robberto-carlo/vanttec-USV-OpenLab-2026.git
cd vanttec-USV-OpenLab-2026
```

### Camera Setup

Check that the Raspberry Pi recognizes the camera:

```bash
ls /dev/video*
```

The supplied run scripts expect the camera at `/dev/video0` and a Wayland graphical session with the socket `/run/user/1000/wayland-0`. Adjust the script for your local device and session if they differ.

### Docker Build

Build the image from the repository root:

```bash
sudo docker build -t vanttec-usv .
```

---

## Running the System

Launch the main vision application:

```bash
./run.sh
```

The script runs the Docker container with camera access and connects it to the Raspberry Pi's graphical session. The main executable is `build/vanttecUSV`.

Press `Esc` while the OpenCV window is active to stop the program.

---

## Color Calibration

The standalone calibration tool displays the live camera feed and allows color segmentation values to be adjusted interactively. The resulting parameters can be used in the main vision system.

```bash
./runCalibration.sh
```

This uses the same Docker image and runs `build/calibrarColor`. Press `Esc` in the OpenCV window to exit.

---

## Repository Structure

```text
vanttec-USV-OpenLab-2026/
├── assets/
│   └── object_detection.gif
├── docs/
│   └── VantTEC_USV_Documentation.pdf
├── src/
│   ├── main.cpp
│   ├── Vision.cpp
│   └── calibrarColor.cpp
├── include/
│   └── Vision.hpp
├── CMakeLists.txt
├── CMakePresets.json
├── Dockerfile
├── run.sh
├── runCalibration.sh
└── README.md
```

---

## Technologies

- **C++17:** main programming language.
- **OpenCV:** image capture, computer vision and color segmentation.
- **CMake 3.20+:** build configuration.
- **Docker:** reproducible development and runtime environment.
- **Raspberry Pi OS:** target operating system.
- **Git / GitHub:** version control.

---

## Developer

<p align="center">
  <strong>Roberto Carlo Ponce de León Ruvalcaba</strong><br>
  <em>Computer Vision & C++ Development</em>
</p>
