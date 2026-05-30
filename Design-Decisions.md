# Design Decisions

This page documents important architectural and implementation decisions made throughout the Drone-2026 project.

The purpose of this page is to provide context for future team members and explain the reasoning behind major system design choices.

Many of these decisions were made after extensive testing, debugging, and competition preparation.

---

# Position Control vs Velocity Control

## Initial Approach

Early versions of the system relied heavily on velocity-based control.

In this approach, commands specify how fast the drone should move rather than where it should go.

Advantages:

* Flexible
* Suitable for reactive control
* Commonly used in robotics

---

## Issues Encountered

Velocity control introduced several challenges:

* Continuous command updates were required
* Additional hover logic was needed
* Navigation behavior became harder to predict
* Backend complexity increased significantly

If velocity commands stopped unexpectedly, the vehicle behavior was not always desirable.

---

## Final Approach

The project gradually transitioned toward position-based control for most navigation tasks.

Advantages:

* Absolute target locations
* Simpler mission logic
* More predictable behavior
* Reduced backend complexity

This significantly simplified navigation and reduced the need for repeatedly issuing hover commands.

---

# Browser-Based Ground Station

## Decision

The team chose to build a browser-based interface instead of relying exclusively on QGroundControl.

---

## Motivation

Advantages included:

* Accessible from any device
* No software installation required
* Custom mission-specific controls
* Easier operator workflow

---

## Features Enabled

The browser interface provided:

* Live video streaming
* Screenshot capture
* Payload release
* Water spray controls
* Distance measurement
* Mission monitoring

---

# RTSP Streaming Architecture

## Decision

RTSP was selected as the primary video streaming solution.

---

## Advantages

* Easy integration
* Lightweight deployment
* Compatible with existing infrastructure

---

## Limitations

During testing, it was observed that:

* Additional viewers increased latency
* Additional viewers reduced frame rate
* Additional viewers reduced stream quality

The system was therefore optimized around a small number of active viewers.

---

# Isaac ROS Deployment

## Decision

Isaac ROS was deployed inside Docker containers.

---

## Motivation

Advantages included:

* Reproducible environments
* Easier dependency management
* Isolation from host system packages
* Simpler deployment across machines

---

## Nvblox Integration

The project backported a newer version of nvblox to the Isaac ROS 3.2 ABI used by the team.

Conceptually:

```text
Docker
   |
   └── Isaac ROS
            |
            └── nvblox
```

This approach simplified development while maintaining compatibility with the rest of the software stack.

---

# Static Obstacle Avoidance

## Decision

The obstacle avoidance system focused primarily on static no-fly zones.

---

## Motivation

Static avoidance provided:

* Predictable behavior
* Easier testing
* Lower computational requirements
* Faster development timeline

---

## Future Improvements

Potential future work includes:

* Dynamic obstacle avoidance
* LiDAR integration
* Real-time obstacle mapping
* Dynamic path replanning

---

# PX4 + MAVROS Architecture

## Decision

The project adopted PX4 together with MAVROS as the primary flight control interface.

---

## Advantages

* Large community support
* Mature flight stack
* Strong ROS integration
* Extensive telemetry support
* Flexible mission control

---

## Result

This architecture allowed software modules to interact with the flight controller through ROS topics and services while leveraging PX4's proven flight control capabilities.

---

# Lessons Learned

Several decisions throughout the season were strongly influenced by practical testing rather than theoretical design.

A recurring lesson was that simplicity and reliability often outperform more sophisticated solutions in competition environments.

Whenever possible, preference was given to:

* Simpler architectures
* Easier debugging
* More predictable behavior
* Reduced operational complexity

These principles guided many of the final system design choices.
