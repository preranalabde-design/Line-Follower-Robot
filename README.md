# Line Follower Robot

An Arduino-based autonomous robot that follows a predefined path using two infrared (IR) sensors. The sensors detect the line and send digital signals to the Arduino Uno. The Arduino processes these signals and controls the two DC motors through an L298N motor driver to move the robot forward, turn left, turn right, or stop.

## Project Overview

This project demonstrates the basic working of an autonomous mobile robot using:
- Infrared sensors for line detection
- Arduino Uno for decision-making and control
- L298N motor driver for controlling the DC motors
- Two DC geared motors for movement

## Components Used

- Arduino Uno
- 2 × IR sensor modules (left and right)
- L298N motor driver module
- 2 × DC geared motors
- 7–12 V DC power supply
- Power switch
- Robot chassis, wheels and connecting wires

## Circuit Diagram

Save the circuit image in the repository with the filename `circuit-diagram.webp` so it appears below:

![Line Follower Robot Circuit Diagram](circuit-diagram.webp)

## Pin Connections

### IR Sensors

| Component | Arduino pin |
|---|---:|
| Right IR sensor output | D11 |
| Left IR sensor output | D12 |

Connect the sensor VCC and GND pins to the appropriate Arduino supply and GND.

### L298N Motor Driver

| Motor driver connection | Arduino pin |
|---|---:|
| Right motor enable (ENA) | D6 |
| Right motor input 1 (IN1) | D7 |
| Right motor input 2 (IN2) | D8 |
| Left motor enable (ENB) | D5 |
| Left motor input 1 (IN3) | D9 |
| Left motor input 2 (IN4) | D10 |

Connect the two DC motors to the motor driver's output terminals. Connect the motor supply to the driver's motor-power input. The Arduino and motor driver must share a common GND. Check the motor driver's board labels before making the connections.

## Working Principle

1. The two IR sensors continuously read the surface below the robot.
2. The Arduino reads the right and left sensor signals.
3. Based on the two digital readings, the Arduino controls the direction and speed of both motors through the L298N driver.
4. The robot moves, turns, or stops according to the logic in the program.

### Movement Logic Used in the Code

| Right sensor | Left sensor | Robot action |
|---|---|---|
| LOW | LOW | Move forward |
| HIGH | LOW | Turn right |
| LOW | HIGH | Turn left |
| HIGH | HIGH | Stop |

**Note:** This table describes the exact logic programmed in this repository. IR sensor modules can have different output polarities and adjustment settings. If your robot does not follow the line correctly, check the sensor outputs and adjust the logic to match your module and track.

## Software

- Arduino IDE
- Arduino Uno board package
- C/C++ (Arduino sketch)

## How to Run

1. Download or clone this repository.
2. Open `Line Follower Robot Code.ino` in the Arduino IDE.
3. Select **Tools → Board → Arduino Uno**.
4. Select the correct COM port.
5. Connect the Arduino Uno to your computer using a USB cable.
6. Upload the sketch.
7. Place the robot on a suitable line track and switch on its motor power.

## Code Configuration

The main settings are defined at the top of the sketch:

```cpp
#define IR_SENSOR_RIGHT 11
#define IR_SENSOR_LEFT 12
#define MOTOR_SPEED 180
```

`MOTOR_SPEED` sets the motor PWM value used by the program. Its value can be adjusted to suit the motors, chassis and track.

## Applications

- Learning the basics of robotics and embedded systems
- Understanding IR sensor interfacing
- Practising motor control and Arduino programming
- Basic autonomous navigation demonstrations

## Future Improvements

- Add more sensors for better line detection.
- Add speed adjustment and smoother turning.
- Add obstacle detection.
- Improve the control logic for curves and complex tracks.

## Author

**Your Name**

---

If you use or modify this project, you can mention this repository as the source.
