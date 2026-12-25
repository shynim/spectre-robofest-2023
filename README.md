# Spectre: SLIIT Robofest 2023

**2nd Runner-Up, SLIIT Robofest 2023, School Category**

Firmware for an autonomous line-following robot built for the SLIIT Robotics Challenge 2023, School Category. The robot solves a line maze, picks up a cube, identifies its colour, and delivers it along the matching route.

<img src="docs/robot.jpg" alt="The robot during assembly, showing its arm and Arduino Mega wiring" width="480">

## What the robot does

1. **Solves the line maze** using the left-hand rule, handling left, right, T and dead-end junctions.
2. **Picks up the cube.** A time-of-flight sensor measures the distance and the arm grabs it.
3. **Reads the colour** by majority vote over 100 samples and shows red or blue on an LED.
4. **Delivers the cube** along the route for that colour and places it.
5. **Returns** to the pickup square.

## Hardware

| Part | Use |
|---|---|
| Arduino Mega 2560 | Main controller |
| 16-channel QTR sensor array | Line position and junctions |
| 2 DC motors with encoders | Drive and distance measurement |
| VL53L0X time-of-flight sensor | Cube distance and start trigger |
| Colour sensor | Cube colour |
| 2 servos | Arm and gripper |
| RGB LED and buzzer | Status |

Pin assignments and tuning values are in `lib/Variables/Variables.cpp`.

## Build and upload

Requires [PlatformIO](https://platformio.org). Library dependencies install automatically.

```bash
pio run -t upload
```

On power-up the robot calibrates its line sensor by turning over the line. Hold a hand within 6 cm of the front sensor to start the run.

## Repository layout

| Path | Contents |
|---|---|
| `src/main.cpp` | Maze solving and task sequence |
| `lib/SensorPanel`, `lib/PID`, `lib/MotorDriver` | Line sensing and motion control |
| `lib/Arm`, `lib/Colour` | Gripper and colour detection |

## Team Spectre

Maliyadeva College, Kurunegala

- Malindu Bandara
- Nimesh Muthunayaka
- Kanchana Dissanayaka
