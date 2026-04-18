# PX4 MAVROS API Documentation

## Overview

This documentation covers the unified PX4 interface for the drone-2026 project, which combines three core modules:
- **px4_interface.py**: Main unified entry point
- **px4_getters.py**: Telemetry reception and caching via ROS 2 subscriptions
- **px4_setters.py**: Flight control APIs via MAVROS services and publishers

**Architecture**: The `PX4Interface` class uses multiple inheritance from both `PX4Getters` and `PX4Setters` to provide a single, unified interface for all drone operations.

## 1. PX4 Process Management (px4_interface.py)

### Core Data Structures

```python
_autopilot = None     # Global PX4 instance
_px4_process = None   # Global PX4 boot process tracker
```

### Functions

#### `boot_px4(fcu_url="serial:///dev/ttyUSB0:921600", namespace="mavros")`
Boot PX4 via ros2 launch command. Returns a `subprocess.Popen` object if successful, `None` if failed.

| Parameter | Description |
|-----------|-------------|
| `fcu_url` | FCU URL — SITL: `"udp://127.0.0.1:14540"`, Serial: `"serial:///dev/ttyUSB0:921600"`, WiFi: `"udp://192.168.1.100:14540"` |
| `namespace` | MAVROS namespace (default: `"mavros"`) |

#### `stop_px4()`
Stop the PX4/MAVROS process gracefully. Returns `bool`. Sends `SIGTERM`, waits 5s, falls back to `SIGKILL`.

#### `get_px4_status()`
Get the current status of the PX4 boot process. Returns `str`: `"Not started"`, `"Running (PID: XXXX)"`, or `"Stopped (exit code: N)"`.

#### `init_px4(node_name="px4_interface", namespace="mavros")`
Initialize the global PX4 interface and connect to MAVROS. Returns the global `PX4Interface` object. Initializes ROS 2, creates the interface instance, calls `connect()`, and stores it in `_autopilot`.

#### `get_px4()`
Get the global PX4 interface singleton. Returns `PX4Interface` or `None` if not initialized. Must call `init_px4()` first.

## 2. Telemetry Interface (px4_getters.py)

### Core Data Structures

**Telemetry storage** (hold latest received messages):
```python
self.current_state = None              # Flight state (armed, mode, etc.)
self.current_position = None           # Local position (x, y, z)
self.battery_status = None             # Battery voltage, current, percentage
self.current_gps = None                # GPS location (lat, lon, alt)
self.current_attitude = None           # IMU attitude (quaternion)
self.extended_state = None             # Extended state (landed, failsafe, etc.)
self.home_position = None              # Home location (lat, lon, alt)
self.current_velocity = None           # Velocity (deprecated, use velocity_local)
self.current_odometry = None           # Odometry (pose + twist)
self.current_velocity_body = None      # Body-frame velocity
self.current_velocity_local = None     # Local-frame velocity
self.current_altitude = None           # Altitude data (AMSL, relative, terrain)
self.current_gps_raw_1 = None          # GPS1 raw data
self.current_gps_raw_2 = None          # GPS2 raw data
self.current_gps_velocity = None       # GPS-derived velocity
self.current_gps_raw_fix = None        # GPS raw/fix data
self.current_rtk_1 = None              # RTK data from GPS1
self.current_rtk_2 = None              # RTK data from GPS2
self.current_rtk_baseline = None       # RTK baseline vector
self.current_camera_frame = None       # Latest camera frame (numpy array)
```

**Configuration**:
```python
self.namespace = "mavros"
self.connected = False
self.timeout = 30                      # Default connection timeout (seconds)
self.cv_bridge = CvBridge()
```

### Connection Management

#### `connect()`
Connect to MAVROS and block until connection is established (up to `self.timeout` seconds). Returns `bool`.

#### `disconnect()`
Gracefully disconnect from MAVROS and destroy the ROS 2 node. Returns `None`.

### Basic Status

#### `is_armed()`
Returns `bool` — `True` if motors are enabled.

#### `is_landed()`
Returns `bool` — `True` if landed. Uses `extended_state.landed_state` (1 = landed).

### Position & Movement

#### `get_location()`
Returns `dict` with `"x"`, `"y"`, `"z"` (meters, local NED frame), or `None`.

#### `get_altitude()`
Returns `float` — current altitude in meters. Shorthand for `get_location()["z"]`.

#### `get_gps_location()`
Returns `dict` with `"latitude"`, `"longitude"`, `"altitude"`, or `None`. Source: `/mavros/global_position/global` (EKF-filtered).

#### `get_home_location()`
Returns `dict` with `"latitude"`, `"longitude"`, `"altitude"`, or `None`.

#### `get_velocity()`
Returns `dict` with `"x"`, `"y"`, `"z"` (m/s), or `None`. **Deprecated** — prefer `get_velocity_local()` or `get_velocity_body()`.

### Battery & Power

#### `get_battery_status()`
Returns `dict` with `"voltage"` (V), `"current"` (A), `"percentage"` (0–1), or `None`.

### Advanced Telemetry

#### `get_odometry()`
Returns full odometry in local NED frame, or `None`.
```python
{
    "position": {"x", "y", "z"},
    "orientation_quaternion": {"x", "y", "z", "w"},
    "orientation_euler_rad": {"roll", "pitch", "yaw"},
    "linear_velocity": {"x", "y", "z"},
    "angular_velocity": {"x", "y", "z"}
}
```

#### `get_pose()`
Returns local pose with quaternion-to-Euler conversion, or `None`.
```python
{
    "position": {"x", "y", "z"},
    "orientation_quaternion": {"x", "y", "z", "w"},
    "orientation_euler_rad": {"roll", "pitch", "yaw"}
}
```

#### `get_velocity_local()`
Returns velocity in local NED frame (doesn't rotate with drone), or `None`. Best for navigation planning.
```python
{"linear": {"x", "y", "z"}, "angular": {"x", "y", "z"}}
```

#### `get_velocity_body()`
Returns velocity in body FRD frame (rotates with drone), or `None`. Best for stability monitoring and sideslip detection.
```python
{"linear": {"x", "y", "z"}, "angular": {"x", "y", "z"}}
```

#### `get_acceleration()`
Returns IMU-derived acceleration and attitude (m/s², rad/s), or `None`.
```python
{
    "linear_acceleration": {"x", "y", "z"},
    "angular_velocity": {"x", "y", "z"},
    "orientation_quaternion": {"x", "y", "z", "w"},
    "orientation_euler_rad": {"roll", "pitch", "yaw"}
}
```

#### `get_altitude_data()`
Returns detailed altitude info, or `None`.

| Key | Description |
|-----|-------------|
| `"amsl"` | Altitude above mean sea level (m) |
| `"local"` | Local altitude (m) |
| `"relative"` | Relative altitude above takeoff (m) |
| `"terrain"` | Terrain altitude below vehicle (m) |
| `"bottom_clearance"` | Clearance to ground (m) |
| `"monotonic"` | Monotonically increasing altitude (m) |

### GPS

#### `get_gps_raw_fix()`
Returns raw GPS fix from `/mavros/global_position/raw/fix` with `"latitude"`, `"longitude"`, `"altitude"`, `"position_covariance"`, `"position_covariance_type"`, or `None`. For navigation, prefer `get_gps_location()`.

#### `get_gps_raw(gps_id=1)`
Returns raw GPS data from `/mavros/gpsstatus/gpsX/raw`, or `None`.

| Key | Description |
|-----|-------------|
| `"fix_type"` | 0=no fix, 1=GPS, 2=DGPS, 4=RTK fixed, 5=RTK float |
| `"lat"`, `"lon"`, `"alt"` | Position (mm) |
| `"satellites_visible"` | Number of satellites |
| `"eph"`, `"epv"` | Horizontal/vertical accuracy (mm) |
| `"vel"` | Ground speed (cm/s) |
| `"h_acc"`, `"v_acc"` | Horizontal/vertical accuracy (mm) |

#### `get_gps_velocity()`
Returns GPS-derived velocity in local NED from `/mavros/global_position/raw/gps_vel`, or `None`.
```python
{"linear": {"x", "y", "z"}, "angular": {"x", "y", "z"}}
```

### RTK

#### `get_rtk_data(gps_id=1)`
Returns RTK telemetry from `/mavros/gpsstatus/gpsX/rtk`, or `None`.

| Key | Description |
|-----|-------------|
| `"rtk_health"` | 0=not available, 1=ok |
| `"rtk_rate"` | Update rate (Hz) |
| `"nsats"` | Satellites in RTK solution |
| `"baseline_a/b/c"` | Baseline vector (mm) |
| `"accuracy"` | RTK accuracy (mm) |
| `"iar_num_hypotheses"` | Integer ambiguity resolution count |

#### `get_rtk_baseline()`
Returns RTK baseline vector from `/mavros/gps_rtk/rtk_baseline`, or `None`. The baseline is the distance vector from the ground RTK station to the drone: `Drone Position = Ground Station + Baseline Vector`.

| Key | Description |
|-----|-------------|
| `"rtk_health"` | 0=not available, 1=ok |
| `"baseline_a_mm"` | East component (mm) |
| `"baseline_b_mm"` | North component (mm) |
| `"baseline_c_mm"` | Up component (mm) |
| `"accuracy"` | Baseline accuracy (mm) |

### Camera

#### `get_camera_frame()`
Returns latest RealSense D455 frame as `numpy.ndarray` (BGR, height×width×3), or `None`. Source: `/camera/camera/color/image_raw`.

#### `display_camera_frames(window_name="RealSense D455 - Camera Feed", fps_limit=30)`
Display camera frames in real-time with FPS counter. Blocking — run in a separate thread for production. Press `'q'` to quit. Returns `bool`.

#### `save_camera_frame(filepath="camera_frame.png")`
Save the latest camera frame to a file. Supports PNG, JPG, BMP, etc. Returns `bool`.

#### `get_camera_frame_shape()`
Returns `tuple` (height, width) or (height, width, channels), or `None`.

#### `print_camera_status()`
Print camera reception status and diagnostics including resolution, staleness, and topic name.

### Debugging

#### `print_telemetry_summary()`
Print a human-readable summary of all current telemetry including position, orientation, velocity, GPS, and battery.

#### `print_telemetry_health(stale_after_sec=2.0)`
Check which telemetry streams are active, stale, or missing. Marks topics as `OK`, `STALE`, or `NO DATA`.

#### `get_full_telemetry_snapshot()`
Returns a structured `dict` of all available telemetry organized by category. Useful for logging and external system integration.
```python
{"status", "battery", "home", "gps_location", "gps_raw_fix", "odometry",
 "pose", "velocity_body", "velocity_local", "acceleration", "altitude",
 "gps_raw_1", "gps_raw_2", "gps_velocity", "rtk_1", "rtk_2", "rtk_baseline"}
```

## 3. Control Interface (px4_setters.py)

### Core Clients Initialized in `__init__`

```python
# Service clients
self.arming_client         # /mavros/cmd/arming        (CommandBool)
self.set_mode_client       # /mavros/set_mode           (SetMode)
self.takeoff_client        # /mavros/cmd/takeoff        (CommandTOL)
self.land_client           # /mavros/cmd/land           (CommandTOL)
self.home_client           # /mavros/cmd/set_home       (CommandHome)
self.param_set_client      # /mavros/param/set          (ParamSet)

# Publishers
self.setpoint_pub          # /mavros/setpoint_position/local    (PoseStamped)
self.velocity_setpoint_pub # /mavros/setpoint_velocity/cmd_vel  (TwistStamped)
```

### Arming / Disarming

#### `arm_vehicle(timeout=20)`
Arm the vehicle (enable motors). Returns `bool`. Sends `CommandBool(True)` and waits for response.

#### `disarm_vehicle(timeout=20)`
Disarm the vehicle (disable motors). Returns `bool`. Vehicle should not be in flight.

### Flight Modes

#### `change_mode(mode_name, timeout=30)`
Change the vehicle's flight mode. Returns `bool`.

| Mode | Purpose |
|------|---------|
| `STABILIZE` | Attitude hold, manual throttle |
| `GUIDED` | Follow setpoints |
| `AUTO` | Pre-programmed mission |
| `RTL` | Return to launch |
| `LAND` | Automatic landing |
| `OFFBOARD` | Full autonomous (PX4 only, requires continuous setpoints) |

### Takeoff / Landing

#### `takeoff(altitude, timeout=60)`
Arm, switch to GUIDED, and climb to `altitude` meters. Monitors `current_position.z` until 95% of target is reached. Returns `bool`.

#### `land(timeout=60)`
Descend and land at current location. Motor cutoff happens automatically. Returns `bool`.

### Navigation

#### `goto_location(lat, lon, alt, timeout=60)`
Publish a single local position setpoint (X, Y, Z in meters). Returns `bool`. Note: `lat`/`lon` parameters are legacy names for local X/Y coordinates.

#### `send_position_setpoint(x, y, z)`
Publish one local NED position setpoint (meters). Returns `bool`. For continuous navigation, call in a loop.

#### `send_velocity_setpoint(vx, vy, vz, yaw_rate=0.0)`
Publish a local NED velocity setpoint (m/s). Returns `bool`. **Must be called continuously at >2 Hz in OFFBOARD mode** or PX4 will exit OFFBOARD automatically.

| Parameter | Frame | Direction |
|-----------|-------|-----------|
| `vx` | Local NED | North |
| `vy` | Local NED | East |
| `vz` | Local NED | Down (positive = descending) |
| `yaw_rate` | — | rad/s |

### Position Holding

#### `hold_current_position()`
Publish a setpoint equal to the current local pose (hover in place). Returns `bool`.

### OFFBOARD Mode

#### `start_offboard(warmup_count=20, warmup_dt=0.05)`
Warm up the setpoint stream and switch to OFFBOARD mode. Returns `bool`. Publishes zero-velocity setpoints `warmup_count` times before requesting mode change — required because PX4 rejects OFFBOARD without prior setpoint flow.

### RC Override

#### `set_rc_channel(channel, pwm_value, timeout=30)`
Set RC channel PWM value (1000–2000 µs). **Not yet implemented** — returns `False`.

## Quick Reference Tables

### Telemetry Topics (ROS 2)

| Topic | Message Type | Frame | Purpose |
|-------|--------------|-------|---------|
| `/mavros/state` | State | N/A | Armed/mode/connected |
| `/mavros/local_position/pose` | PoseStamped | local NED | Local position + orientation |
| `/mavros/local_position/velocity_local` | TwistStamped | local NED | Velocity in local frame |
| `/mavros/local_position/velocity_body` | TwistStamped | body FRD | Velocity in body frame |
| `/mavros/global_position/global` | NavSatFix | N/A | GPS location (EKF-filtered) |
| `/mavros/global_position/raw/fix` | NavSatFix | N/A | GPS raw data |
| `/mavros/battery` | BatteryState | N/A | Battery voltage/current |
| `/mavros/extended_state` | ExtendedState | N/A | Landed state, failsafe |
| `/mavros/altitude` | Altitude | N/A | Multiple altitude types |
| `/mavros/imu/data` | Imu | body FRD | IMU acceleration + attitude |
| `/mavros/gpsstatus/gps1/raw` | GPSRAW | N/A | GPS1 raw telemetry |
| `/mavros/gpsstatus/gps1/rtk` | GPSRTK | N/A | GPS1 RTK solution |
| `/mavros/gps_rtk/rtk_baseline` | RTKBaseline | N/A | RTK baseline vector |
| `/camera/camera/color/image_raw` | Image | N/A | RealSense D455 frames |

### Service Calls (ROS 2)

| Service | Type | Purpose |
|---------|------|---------|
| `/mavros/cmd/arming` | CommandBool | Arm/disarm motors |
| `/mavros/set_mode` | SetMode | Change flight mode |
| `/mavros/cmd/takeoff` | CommandTOL | Initiate takeoff |
| `/mavros/cmd/land` | CommandTOL | Initiate landing |
| `/mavros/cmd/set_home` | CommandHome | Set home position |
| `/mavros/param/set` | ParamSet | Set PX4 parameter |

## Complete Usage Example

```python
import rclpy
from px4_interface import init_px4, get_px4, boot_px4, stop_px4
import time

boot_px4(fcu_url="serial:///dev/ttyUSB0:921600")
time.sleep(5)

autopilot = init_px4()
if not autopilot.connected:
    stop_px4()
    exit(1)

autopilot.print_telemetry_health()

battery = autopilot.get_battery_status()
home = autopilot.get_home_location()
gps = autopilot.get_gps_location()

autopilot.arm_vehicle()
time.sleep(2)
autopilot.takeoff(altitude=10.0)
time.sleep(5)

if autopilot.start_offboard():
    for i in range(50):
        autopilot.send_velocity_setpoint(vx=1.0, vy=0.0, vz=0.0)
        time.sleep(0.05)
    autopilot.send_velocity_setpoint(vx=0.0, vy=0.0, vz=0.0)
    time.sleep(2)

autopilot.land()
autopilot.disarm_vehicle()
autopilot.print_telemetry_summary()
autopilot.disconnect()
stop_px4()
```

## Troubleshooting

**"Not connected to MAVROS"** — Ensure MAVROS is running, FCU is powered, and namespace matches (default: `"mavros"`).

**Telemetry showing "NO DATA" or "STALE"** — Run `print_telemetry_health()` to identify missing topics. Check MAVROS config and FCU output.

**OFFBOARD mode failing** — Use `start_offboard()` which includes the required setpoint warmup. Check PX4 logs for rejection reasons.

**Velocity commands not working** — Confirm OFFBOARD mode is active. Setpoints must be published continuously at >2 Hz.

**RTK showing "NO DATA"** — RTK requires compatible hardware and base station. May take several minutes to achieve fixed solution.

**Camera frames not arriving** — Ensure `camera_streamer.py` is running on Jetson. Check network and `/camera/camera/color/image_raw` topic. Install: `pip install cv-bridge`.

---
**Last Updated**: April 18, 2026 | **Version**: 1.0 | **Framework**: ROS 2 (rclpy) + MAVROS + PX4