# Autonomous Takeoff and Landing

**LinkedIn Demonstration:** [Watch the flight demonstration](https://lnkd.in/p/gDKXjMgT)

The first autonomous flight milestone achieved as part of the **NIDAR 2026–27** challenge.

## Flight Configuration

| Parameter | Value |
|---|---|
| Flight Controller Firmware | ArduPilot |
| Robotics Middleware | ROS 2 |
| Communication Interface | MAVROS |
| Flight Mode | `AUTO` |
| Takeoff Altitude | 4 meters |
| Hover Duration | 30 seconds |
| Altitude Setting | Configurable Parameter |

## Mission Objective

The objective was to establish a basic autonomous flight workflow using ROS 2 and MAVROS.

- Autonomous takeoff
- Hover at the target altitude
- Autonomous landing

## Challenges Faced

During the initial integration and testing, we encountered several issues:

- MAVROS connection issues.
- Pre-arm check failures.
- Service timeouts during flight commands.
- ROS 2 topics not publishing as expected.

**Debugging and Troubleshooting:**

Spent time debugging MAVROS connectivity, checking ROS 2 topics, monitoring services, and understanding the communication between ROS 2 and the flight controller.

## Test Results

Successfully completed the initial autonomous flight test.

- **Takeoff Altitude:** 4 meters
- **Hover Duration:** 30 seconds
- **Flight Mode:** `AUTO`
- **Result:** Successful takeoff, hover, and landing.
