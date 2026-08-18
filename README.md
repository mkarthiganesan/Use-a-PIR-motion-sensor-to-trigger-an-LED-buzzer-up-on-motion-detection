# Use-a-PIR-motion-sensor-to-trigger-an-LED-buzzer-up-on-motion-detection
PIR Motion Sensor with LED/Buzzer

Aim

To interface a PIR (Passive Infrared) motion sensor with an Arduino Uno and activate an LED and buzzer when motion is detected.

Apparatus Required

| S. No. | Component                    |    Quantity |
| ------ | ---------------------------- | ----------: |
| 1      | Arduino Uno                  |           1 |
| 2      | PIR Motion Sensor (HC-SR501) |           1 |
| 3      | LED                          |           1 |
| 4      | Buzzer                       |           1 |
| 5      | 220 Ω Resistor               |           1 |
| 6      | Breadboard                   |           1 |
| 7      | Jumper wires                 | As required |
| 8      | USB cable                    |           1 |
| 9      | Computer/Laptop              |           1 |

Circuit Diagram
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/1dbbbb35-f214-43d2-bb54-1f19d3043850" />

Theory

A PIR (Passive Infrared) sensor detects motion by sensing changes in infrared radiation emitted by objects, particularly humans and animals.

The HC-SR501 PIR sensor provides a digital output:

LOW (0) → No motion detected.
HIGH (1) → Motion detected.

The Arduino continuously monitors the PIR sensor output. When motion is detected, the Arduino sets the LED and buzzer pins HIGH, causing the LED to glow and the buzzer to sound. When no motion is detected, both are switched OFF.

Procedure

1.Place the PIR sensor, LED, and buzzer on the breadboard.
2.Connect the VCC and GND pins of the PIR sensor to the Arduino's 5V and GND respectively.
3.Connect the PIR sensor's OUT pin to digital pin 2 of the Arduino.
4.Connect the LED to digital pin 8 through a 220 Ω resistor.
5.Connect the buzzer to digital pin 9.
6.Connect the negative terminals of the LED and buzzer to GND.
7.Connect the Arduino Uno to the computer using a USB cable.
8.Upload the Arduino program to the board.
9.Allow the PIR sensor a short initialization period after powering the circuit.
10.Move a hand or person in front of the PIR sensor.
11.Observe that the LED glows and the buzzer sounds when motion is detected.
12.When the motion stops, the LED and buzzer turn OFF after the sensor output returns LOW.

Arduino Program












Circuit Connection














Output 









Result

