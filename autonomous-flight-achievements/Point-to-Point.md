# Autonomous Point-to-Point Navigation

**LinkedIn Demonstration:** [Watch the flight demonstration](https://lnkd.in/p/ge3m-knd)

An autonomous point-to-point navigation milestone achieved as part of the **NIDAR 2026–27** challenge.

## Flight Configuration

| Parameter | Value |
|---|---|
| Flight Controller Firmware | ArduPilot |
| Robotics Middleware | ROS 2 |
| Communication Interface | MAVROS |
| Navigation Mode | AUTO |
| Navigation Type | GPS-based Point-to-Point |

## Mission Objective

The objective was to execute an autonomous point-to-point navigation mission using ROS 2 and MAVROS.

- Autonomous takeoff.
- Navigate to a predefined GPS coordinate.
- Execute Return to Launch (RTL).
- Autonomous landing.

## Challenges Faced

During development and testing, we encountered several challenges:

- MAVROS connection and communication issues.
- GPS coordinate and waypoint handling.
- ROS 2 service calls and topic monitoring.
- Ensuring reliable waypoint navigation and RTL execution.

**Debugging and Troubleshooting:**

Spent time debugging ROS 2 code, monitoring MAVROS topics and services, handling GPS coordinates, and understanding how the flight controller executes autonomous missions.

## Test Results

Successfully executed the autonomous point-to-point mission.

- **Takeoff:** Autonomous.
- **Navigation:** Launch Position → Target Point.
- **Return:** Target Point → Launch Position.
- **Landing:** Autonomous.
- **Result:** Successful point-to-point navigation and Return to Launch.

An important step towards fully autonomous drone navigation and multi-drone coordination.
