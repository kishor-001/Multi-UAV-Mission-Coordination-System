
# Autonomous Takeoff and Landing

A practical autonomous flight milestone completed as part of the **Multi-UAV Mission Coordination System** for **NIDAR 2026–27**.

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

## Demonstration

- **LinkedIn Post:** [View the flight milestone](LINKEDIN_POST_URL)
- **Flight Demonstration:** [Watch the video](./media/takeoff-land.mp4)

## Related Project

This milestone is part of the [Multi-UAV Mission Coordination System](../../README.md), developed for NIDAR 2026–27.

## Team

- [Kishor Kumar](https://github.com/kishor-001)
- [Gideon Jacob](https://github.com/gideon-jacob)
- [Pawan Sai](https://github.com/pawansai-code)






