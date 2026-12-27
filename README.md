# MY FIRST DIY CAR

<img width="594" height="259" alt="image" src="https://github.com/user-attachments/assets/1ebdd0fd-9ae6-4f67-b284-7e9b800201c1" />


# Overview

This is my first-ever DIY car, built from scratch with every connection wired by me. My goal is to keep upgrading it across future versions—adding sensors and rebuilding the whole setup to improve it step by step.

# Hardware & Components

4× BO Motors — for movement
1× L298N Motor Driver — for motor control
1× Arduino Uno — intended for serial signal control (see troubleshooting note below)
Battery pack & wiring


# Onshape link

(https://cad.onshape.com/documents/caa5480f3b9edab5edf7e278/w/b2f3c8ee5b0cd537a0a18b8b/e/31a10eab44965b49dfcc27cd)


# Wiring Diagram

This is the wiring I used for my car.

![Wiring Diagram](docs/L298N-forward-wiring.png)


# Serial Monitor Controls  ( It is planned to use this in further builds for this build the arduino did not worked  )
Send these keys in the Arduino Serial Monitor to control the car:

 Key  Action 

 W  Forward 
 A  Left 
 S  Backward
 D  Right 
 X  Stop 

# Note for Reviewer


I tried really hard to get the Arduino Uno working and debugged it across multiple sessions (you can see in the timelapses), but it didn't worked in time. As a result, I wired the car to run directly with the L298N motor driver and battery.


I did not used a pcb because the circuit is so much simple just 1 l298 and 4 motors  So I made a wiring diagram instead of it .

<img width="347" height="218" alt="image" src="https://github.com/user-attachments/assets/52427668-8e89-4783-92a1-9dbba2836569" />

My future plans
- Get the microcontroller/serial control fully working
- Add obstacle/distance sensors in V2
- Rebuild the chassis and wiring cleanly for better reliability
