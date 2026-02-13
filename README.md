# helmet-v1.4rr
This project is an Arduino-based control system for an articulated Iron Man MK3 helmet. It uses high-speed servos with smooth easing transitions to open and close the faceplate and features adjustable LED eye brightness.

Features:
Smooth Motion: Uses the ServoEasing library to prevent jerky movements and mimic the cinematic look.
Dual Servo Control: Synchronized movement for the top and bottom mechanisms.
Interactive Trigger: A push-button (or proximity sensor) toggles the helmet state.
Adjustable LEDs: Real-time eye brightness control using a potentiometer.

Hardware setup:
Microcontroller: Arduino Nano Every (or compatible).
Servos: 2x ES08MA II (or similar micro servos).
Power: 6V DC Power Supply (or 4xAAA batteries).
Input: 1x Push button (Trigger).
Output: LED strips for eyes + 1x Potentiometer (for brightness).

Component  	ArduinoPin	  Description
Trigger Button  	D2	  Toggles Open/Close (Internal Pull-up)
LED Eyes  	D6	  PWM Output for brightness
Potentiometer	  A0	  Controls LED intensity
Top Servo	  D9	  Controls the head/dome mechanism
Bottom Servo  	D10	  Controls the faceplate mechanism

Software Requirements
The project requires the following Arduino library:
ServoEasing: Install it via the Arduino Library Manager.
Note: Ensure you use #include "ServoEasing.hpp" as seen in the source code to avoid compilation errors with newer library versions.

Calibration
You can customize the movement by adjusting these variables in the code:
top_closed / bottom_closed: Angles when the helmet is shut.
top_open / bottom_open: Angles when the helmet is open.
setSpeedForAllServos(190): Change this value to make the helmet open faster or slower.
