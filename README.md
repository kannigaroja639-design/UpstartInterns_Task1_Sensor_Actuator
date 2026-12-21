UpstartInterns – Task 01: Sensor and Actuator

Project Title

Automatic Light Control Using LDR Sensor and Arduino Uno

1. Introduction

- This project is completed as part of Task 01 of the UpstartInterns internship program.
- The project demonstrates how to read input from a sensor and control an output device based on the sensor reading using an Arduino Uno in the Wokwi online simulator.

2. Objective

- Read data from an IR sensor.
- Process the sensor reading using Arduino.
- Control an LED based on sensor input.
- Demonstrate sensor and actuator interaction.
- Create a wiring diagram using Wokwi.

3. Components Used

- Arduino Uno
- IR Obstacle Detection Sensor
- LED
- 220Ω Resistor
- Connecting wires

4. Software and Tools

- Wokwi Online Simulator
- Arduino IDE (optional)
- GitHub

5. Working Principle

1. The IR sensor detects the presence of an object.
2. The sensor sends a digital signal to the Arduino.
3. Arduino reads the sensor value at regular 100 millisecond intervals.
4. When an object is detected, the LED turns ON.
5. When no object is detected, the LED turns OFF.

6. Pin Connections

Component| Arduino Pin
IR Sensor VCC| 5V
IR Sensor GND| GND
IR Sensor OUT| Digital Pin 2
LED Anode (+)| Digital Pin 9 through 220Ω resistor
LED Cathode (-)| GND

7. Arduino Source Code

- The Arduino program is available in the "sketch.ino" file.
- The program reads the IR sensor using "digitalRead()" and controls the LED using "digitalWrite()".
- The sensor is checked every 100 milliseconds using the "millis()" function.

8. Simulation Instructions

1. Open the Wokwi website: https://wokwi.com/
2. Create a new Arduino Uno project.
3. Add the required sensor and LED components.
4. Connect the components according to the wiring diagram.
5. Copy the Arduino source code into "sketch.ino".
6. Start the simulation.
7. Change the IR sensor input to test object detection.
8. Observe the LED response.

9. Expected Output

Sensor Condition| LED Status
Object detected| ON
No object detected| OFF

10. Conclusion

- This project demonstrates a basic sensor and actuator system using Arduino Uno in the Wokwi simulator.
- The IR sensor provides input to the Arduino, and the Arduino controls the LED according to the sensor reading.
- The project helped develop an understanding of sensor interfacing, digital input/output operations, and basic embedded system programming.
