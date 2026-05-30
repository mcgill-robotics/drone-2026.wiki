# Troubleshooting

This page documents common issues encountered throughout development, testing, and competition operations.

Before investigating software bugs, always verify that the hardware, networking, telemetry, and PX4 systems are functioning correctly.

---

# MAVROS Not Connecting

## Symptoms

* MAVROS fails to launch
* No telemetry topics available
* Unable to arm
* Unable to control the vehicle
* No heartbeat received

---

## Possible Causes

### Incorrect FCU URL

Verify that the FCU URL matches the configured telemetry port.

Example:

```bash
ros2 launch mavros px4.launch fcu_url:=serial:///dev/ttyTHS1:921600
```

Confirm:

* Device path is correct
* Baud rate is correct
* Telemetry port is configured properly

---

### Telemetry Port Not Configured

Verify telemetry settings inside QGroundControl.

Ensure that:

* MAVLink is enabled
* Correct telemetry port is selected
* Baud rate matches MAVROS

---

### Serial Port Occupied

Check whether another process is already using the telemetry port.

```bash
sudo lsof /dev/ttyTHS1
```

Common culprit:

```bash
screen /dev/ttyTHS1 921600
```

Terminate any existing processes:

```bash
kill <PID>
```

---

# No MAVLink Traffic

## Symptoms

* MAVROS launches successfully
* No telemetry updates
* No heartbeat messages
* Topics remain empty

---

## Verification

Inspect serial traffic:

```bash
screen /dev/ttyTHS1 921600
```

If no MAVLink messages appear:

* Verify PX4 configuration
* Verify telemetry wiring
* Verify baud rate
* Verify power to flight controller

---

# QGroundControl Issues

## QGroundControl Connected but MAVROS Not Working

QGroundControl and MAVROS both communicate with PX4.

In some situations they may appear to interfere with one another.

Potential symptoms:

* Unexpected mode changes
* Parameter updates not behaving as expected
* Temporary control inconsistencies

When debugging, verify whether QGroundControl is actively modifying vehicle parameters or commands.

---

# SSH Connection Issues

## Only One SSH Client Recommended

During testing, the onboard network occasionally became unstable when multiple users maintained simultaneous SSH sessions through the transmitter network.

Recommendations:

* Limit active SSH sessions whenever possible
* Disconnect unused terminals
* Avoid multiple users running heavy processes simultaneously

---

# Video Streaming Issues

## High Latency

### Symptoms

* Delayed video
* Choppy video feed
* Reduced frame rate

### Possible Causes

* Weak wireless connection
* Excessive network traffic
* Multiple active viewers

---

## Multiple Browser Clients

The streaming architecture is optimized for a small number of viewers.

Observations during testing:

* More viewers increase latency
* More viewers reduce frame rate
* More viewers reduce stream quality

Whenever possible, minimize the number of active browser sessions.

---

## Video Feed Not Appearing

Verify:

* Camera is connected
* RTSP service is running
* Browser can access the backend
* Network connection is stable

---

# Payload System Issues

## Payload Does Not Move

Verify:

* Correct output channel
* PWM values being sent
* Hardware wiring
* Power availability

---

## Water Spray Does Not Activate

Verify:

* Correct channel assignment
* PWM output
* Pump power
* Hardware connections

---

# PWM Configuration

QGroundControl commonly uses a PWM range of:

```text
0 - 1000
```

Behavior depends on the connected hardware.

---

## Continuous Rotation Devices

Examples:

* Motors
* Continuous servos

Typical behavior:

```text
< 350      Rotate Direction A
350 - 650  No Movement
> 650      Rotate Direction B
```

---

## Position-Based Actuators

Examples:

* Standard servos
* Fixed-position mechanisms

Typical behavior:

```text
< 350      Minimum Position
350 - 650  Intermediate Range
> 650      Maximum Position
```

Actual values may vary depending on the hardware configuration.

Always verify behavior during bench testing before flight operations.

---

# RTK and GPS Issues

## GPS Not Available

Verify:

* GPS module connected
* GPS has satellite lock
* MAVROS GPS topics are publishing

---

## RTK Not Fixing

Verify:

* RTK base station operating correctly
* RTK corrections being received
* Antenna placement is unobstructed

RTK initialization may take additional time depending on environmental conditions.

---

# Before Every Flight

Recommended pre-flight checklist:

* MAVROS connected
* Telemetry active
* FCU URL verified
* GPS available
* RTK status verified (if applicable)
* Cameras operational
* Browser interface operational
* Payload systems tested
* Battery charged
* QGroundControl connected
* Flight mode verified

Most field issues can be prevented by completing this checklist before takeoff.
