Arduino Ultrasonic Radar System

Project Overview

This project is an Arduino-based Ultrasonic Radar System using an HC-SR04 ultrasonic sensor and a Servo Motor.

The ultrasonic sensor detects objects by measuring the distance, while the servo motor rotates the sensor to scan different angles. The detected distance and angle are displayed using a Processing-based radar visualization.

Components Used

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- Servo Motor (SG90)
- Jumper Wires
- USB Cable

Pin Connections

Component| Arduino UNO
HC-SR04 Trig| D9
HC-SR04 Echo| D10
Servo Signal| D6
Sensor VCC| 5V
Sensor GND| GND
Servo VCC| 5V
Servo GND| GND

Working Principle

1. The servo motor rotates the ultrasonic sensor.
2. The HC-SR04 sensor measures the distance of nearby objects.
3. Arduino processes the distance readings.
4. The readings are sent through serial communication.
5. Processing IDE displays the readings as a radar visualization.

Software Used

- Arduino IDE
- Processing IDE

Project Files

- "radar.ino" – Arduino source code
- "radar circuit.jpeg" – Circuit diagram
- "radar model.jpg.jpeg" – Project model image
- "radar-working.mp4" – Working demonstration video

How to Run

1. Connect the components according to the wiring diagram.
2. Open "radar.ino" in Arduino IDE.
3. Select Arduino UNO and the correct COM port.
4. Upload the code to the Arduino.
5. Open the Processing radar visualization sketch.
6. Select the correct serial port and run the sketch.

Expected Output

A radar-style visualization that displays the detected object's angle and distance.

Conclusion

Successfully developed an Arduino-based ultrasonic radar system that detects nearby objects and visualizes their position using a servo motor and ultrasonic sensor.
