# Welcome to the Drone-2026 Wiki

Welcome to the official documentation for the McGill Robotics Drone Team's 2026 project.

This wiki serves as a central knowledge base for future team members, developers, and researchers working on the drone platform. It contains information ranging from project setup and software architecture to hardware integration, communication systems, testing procedures, and lessons learned throughout the competition season.

The goal of this documentation is not only to explain how the system works, but also to preserve the knowledge accumulated during development, testing, and competition operations.

---

# Wiki Structure

The wiki is organized into several major sections:

```text
|
|______ Project Setup
|
|______ Hardware
|
|______ Software Structure and Diagrams
|
|______ Communication Systems
|
|______ MAVROS & APIs
|
|______ Object Detection
|
|______ Obstacle Avoidance
|
|______ Web Browser Interface
|
|______ Testing
|
|______ Tutorials
|
|______ Troubleshooting
|
|______ Lessons Learned
```

---

## Project Setup

This section explains how to configure a development environment and prepare a machine for software development.

Topics include:

* Virtual Machines
* Docker Containers
* Package Installation
* Repository Setup
* Development Workflow

Every new member should complete this setup before contributing to the project.

---

## Hardware

This section documents the physical drone platforms and onboard hardware used throughout the project.

Topics include:

* Vehicle Platforms
* PX4 Firmware
* Flight Controllers
* Sensors
* Cameras
* Payload Systems
* Communication Devices

---

## Software Structure and Diagrams

This section provides a high-level overview of the software architecture and system design.

Topics include:

* System Architecture
* Package Relationships
* Mission Control Flow
* Data Flow Diagrams
* Design Decisions

Understanding this section is strongly recommended before making changes to the codebase.

---

## Communication Systems

This section documents how different system components communicate with each other.

Topics include:

* MAVLink
* MAVROS
* Telemetry Radios
* Wi-Fi Networks
* Ethernet Connections
* Ground Station Communications

---

## MAVROS & APIs

This section documents the interfaces used by the backend to communicate with the flight controller.

Topics include:

* Flight Commands
* Position Control
* Velocity Control
* Payload Control
* ROS Topics and Services
* Internal APIs

---

## Object Detection

This section documents the vision pipeline used for target detection and localization.

Topics include:

* Camera Setup
* Detection Pipeline
* Coordinate Conversion
* Mission Integration

---

## Obstacle Avoidance

This section explains the obstacle avoidance systems used throughout the project.

Topics include:

* Static No-Fly Zones
* Safe Navigation
* Future Dynamic Avoidance Systems

---

## Web Browser Interface

This section documents the web-based ground control interface.

Topics include:

* Live Video Streaming
* Mission Planning
* Payload Release
* Water Spray Controls
* Screenshots
* Distance Measurement

---

## Testing

This section covers all testing workflows used during development.

Topics include:

* SITL Testing
* Hardware Testing
* Integration Testing
* Flight Testing

---

## Tutorials

This section contains tutorials and learning resources related to the project's core technologies.

Topics include:

* PX4
* MAVROS
* ROS
* Docker
* Computer Vision

---

## Troubleshooting

This section documents common issues encountered during development and deployment.

Topics include:

* FCU Connection Problems
* MAVROS Issues
* QGroundControl Configuration
* RTSP Streaming Problems
* Network Limitations

---

## Lessons Learned

This section summarizes important observations and lessons gathered during the competition season.

Topics include:

* Common Failure Modes
* Operational Recommendations
* Future Improvements
* Competition Insights

This section is intended to help future teams avoid repeating the same mistakes and accelerate future development.

