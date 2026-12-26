# High-Speed Line Follower Robot

A two-wheel line follower robot built for speed. A sensor bar at the front reads the track, and the controller steers by changing the speed of each wheel.

![Line follower robot prototype on the workbench](images/line-follower-prototype.jpg)

*The prototype during wiring and assembly.*

## Design

- **Sensor bar mounted ahead of the wheels**, so the robot sees a curve before the wheels reach it
- **Two independently driven wheels**, which steer by speed difference with no steering mechanism
- **Light, narrow frame**, so the robot can accelerate and change direction quickly
- **Treaded rubber tyres** for grip in corners

## Hardware

| Part | Purpose |
|---|---|
| Multi-sensor line sensor bar | Detects the position of the line |
| Microcontroller board | Reads the sensors and controls the motors |
| Motor driver | Drives the two motors |
| Two geared DC motors with rubber tyres | Movement and steering |
| Lightweight frame | Holds the motors and sensor bar |

## How it works

```mermaid
flowchart LR
    A[Line on track] --> B[Sensor bar]
    B --> C[Microcontroller]
    C --> D[Motor driver]
    D --> E[Left motor]
    D --> F[Right motor]
    E --> G[Robot corrects its path]
    F --> G
    G --> A
```

1. The sensors find where the line is under the robot.
2. The controller works out how far the robot is from the centre of the line.
3. It slows one wheel and speeds up the other to return to the line.
4. This repeats continuously while the robot moves.

## Skills used

Embedded programming, sensor interfacing, motor control, wiring and mechanical assembly.

## Status

Hardware prototype. This repository documents the build. Code and lap times are not included.

## Author

Hithesh S Gowda, Electrical and Electronics Engineering, RRCE Bengaluru
