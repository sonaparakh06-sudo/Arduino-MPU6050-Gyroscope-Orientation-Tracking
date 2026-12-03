MPU6050-Based Inertial Orientation Tracking and Self-Leveling Platform
An Arduino-based embedded systems project that uses an MPU6050
accelerometer and gyroscope for orientation estimation, a complementary
filter for sensor fusion, a servo for single-axis tilt compensation, an
ultrasonic sensor for distance measurement, and a Python application for
real-time visualization.

The project is organized into three development stages: raw sensor
acquisition, tilt estimation and sensor fusion, and Python-based
visualization.
Project Overview
An Arduino Uno reads motion data from the MPU6050. Accelerometer
measurements provide a gravity-based estimate of tilt, while gyroscope
measurements are integrated over time. A complementary filter combines
the two estimates to produce roll and pitch values.

The roll estimate is used to command an SG90 servo for single-axis tilt
compensation. An HC-SR04 measures distance, and an I2C LCD displays
sensor measurements. The Arduino sends data over serial to a Python
visualizer.

Current scope: The servo compensation is single-axis (roll). A
two-axis self-leveling mechanism is a possible future extension, not a
completed feature.

Stage 1: Raw Sensor Data Acquisition
Objective: Interface the MPU6050 with an Arduino Uno and acquire raw
accelerometer and gyroscope measurements.

Implementation - Established I2C communication between the Arduino
Uno and MPU6050. - Initialized the sensor and checked its connection. -
Read acceleration along the X, Y, and Z axes. - Read angular velocity
along the X, Y, and Z axes. - Transmitted sensor readings through the
Serial Monitor.

Concepts - I2C communication - Accelerometer and gyroscope
fundamentals - Sensor interfacing - Serial communication

Stage 2: Tilt Estimation and Sensor Fusion
Objective: Estimate platform orientation from accelerometer and
gyroscope measurements, then use the roll estimate for servo-based tilt
compensation.
Accelerometer-based tilt estimation
- Converted raw accelerometer readings into acceleration values using
  the configured ±2g scale.
- Calculated roll and pitch using trigonometric functions.
- Used gravity as a reference for estimating sensor orientation.
Gyroscope integration and complementary filter
- Converted raw gyroscope readings into angular velocity using the
  configured ±250°/s scale.
- Calibrated gyroscope bias by averaging 200 stationary samples.
- Integrated angular velocity over the measured time step.
- Combined gyroscope integration and accelerometer tilt estimates
  using a complementary filter.
The Stage 2 firmware uses a complementary filter coefficient of 0.98:

angle = 0.98 * (previous_angle + gyro_rate * dt) + 0.02 * accelerometer_angle
Servo tilt compensation
The servo target is calculated from roll:

servo_target = 90 degrees - roll

The target is constrained to the servo's 0°--180° range and smoothed
before being sent to the servo. This is a single-axis compensation
implementation.
Additional sensor and display functions
- HC-SR04 distance measurement.
- LCD1602 I2C display of roll, pitch, and distance.
- Serial output containing roll, pitch, servo angle, and distance.
Stage 3: Python-Based Data Visualization
Objective: Visualize sensor measurements and platform behaviour
using a Python application.

The visualizer.py application: - Reads and parses serial data
containing roll, pitch, servo angle, and distance. - Plots roll and
pitch over time. - Plots servo angle and ultrasonic distance. - Animates
a representation of the tilted sensor board and platform. - Supports
three data sources: - Live serial input from a physical Arduino. -
Replay of a previously recorded serial log. - Synthetic demo data for
testing the visualizer.

The synthetic demo mode is intended to test the visualization
independently; its generated values are not physical sensor
measurements.
Hardware Components
  Component                    Purpose
  Arduino Uno                  Microcontroller
MPU6050                      Accelerometer and gyroscope
SG90 servo motor             Single-axis tilt compensation
HC-SR04                      Distance measurement
LCD1602 with I2C interface   Display of sensor measurements
Wiring Reference
The following signal-pin assignments are used in the Stage 2 Arduino
sketch:

  Component     Signal   Arduino Uno pin
  MPU6050       SDA      A4
MPU6050       SCL      A5
LCD1602 I2C   SDA      A4
LCD1602 I2C   SCL      A5
SG90 servo    Signal   D6
HC-SR04       TRIG     D9
HC-SR04       ECHO     D10

The MPU6050 and LCD share the I2C bus. The sketch uses I2C address
0x68 for the MPU6050 and 0x27 for the LCD. Confirm power and ground
connections against your actual circuit and component specifications.
Firmware Configuration
The Stage 2 sketch is located at:

Arduino/Stage2_Tilt_Estimation/Stage2.ino

The following values are configured in the firmware:

  Parameter                                                     Value
  Complementary filter coefficient                               0.98
Gyroscope calibration samples                                   200
Accelerometer scale assumed                       16384 LSB/g (±2g)
Gyroscope scale assumed                     131 LSB/(°/s) (±250°/s)
Serial baud rate                                             115200
Serial output interval                                        50 ms
Distance measurement interval                                100 ms
LCD update interval                                          200 ms
Servo smoothing                      80% previous value, 20% target

These are firmware configuration values, not measured accuracy or
performance results.
Software and Tools
- Arduino IDE
- Arduino C/C++
- Python
- VS Code
- Wokwi Simulator
- PySerial
- Matplotlib
- Python standard-library modules used by the visualizer: argparse,
  collections, math, re, sys, and time
Running the Python Visualizer
Open a terminal in the Stage 3 directory:

Arduino/Stage3_Python_implementation

Install the required Python packages:
python -m pip install matplotlib pyserial pillow
1. Run with synthetic demo data
This mode does not require an Arduino:
python visualizer.py --demo
2. Replay the included serial log
python visualizer.py --log data.txt
3. Read live data from an Arduino
Upload the Stage 2 sketch to the Arduino, connect it to your computer,
and specify the correct serial port:
python visualizer.py --port COM3
Replace COM3 with the port used by your system (for example,
/dev/ttyUSB0 on many Linux systems).
4. Save a GIF from demo or recorded data
python visualizer.py --log data.txt --save output.gif
GIF export is supported for log and demo sources, not live serial input.
Known Limitations
- Servo-based tilt compensation currently operates on the roll axis
  only.
- Accelerometer-based tilt estimates can be affected by external
  acceleration and vibration.
- Gyroscope integration can accumulate drift; calibration and
  complementary filtering help mitigate this.
- Synthetic demo data is for testing the visualizer and should not be
  represented as physical sensor output.
- Physical orientation accuracy, servo response, and long-duration
  drift have not been quantified in this documentation.
Future Improvements
- Quantitatively evaluate orientation accuracy and gyroscope drift.
- Improve sensor calibration and filtering.
- Investigate more advanced orientation estimation techniques.
- Improve platform stability and servo control.
- Explore a two-axis self-leveling mechanism.
- Improve real-time data acquisition and visualization.
Learning Outcomes
This project has provided practical experience with: -
Microcontroller-based sensor interfacing. - I2C and serial
communication. - Accelerometer and gyroscope data processing. -
Orientation estimation using trigonometry. - Gyroscope integration and
sensor fusion. - Complementary filtering. - Servo control and ultrasonic
distance measurement. - Python-based hardware communication and
real-time data visualization.
This project is being developed incrementally as a hands-on exploration
of embedded systems, sensor processing, and hardware-software
integration.
