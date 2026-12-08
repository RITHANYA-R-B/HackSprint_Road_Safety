# Digital Twin–Enabled Smart Junction Safety and Control System

## Problem Statement
Signalised junctions in Indian cities carry a mix of two-wheelers, cars, autos, buses and ambulances, yet fixed-time signals are still common and safety depends on every driver obeying the light. This causes three connected problems. First, some drivers cross on red or start moving before their green begins. A study in Chennai found that after countdown timers were shown, violations at the end of the red phase rose from 12% to 75% of signal cycles, which puts cross traffic and pedestrians at risk. Second, ambulances get stuck behind queues at red signals, where every lost minute matters. Third, fixed timing gives the same green to a crowded road and an almost empty one, so vehicles wait longer than necessary.

Existing red-light cameras only record a violation after it has happened, and placing full sensing at every junction is too costly for most roads. Commuters, pedestrians, ambulance crews and traffic police are all affected.

## Description
This project is a scaled prototype of a four-road signalised junction in which three modules report to one central controller. The first module, Red-Light Violation Prevention, uses a distance and speed sensor to estimate whether an approaching vehicle can stop before the stop line. If it cannot, a warning is shown to the driver and the controller is asked to extend the all-red interval so that conflicting traffic is protected. If a vehicle does cross on red, a camera saves the image with the time, the road and the signal state. The second module, Emergency Vehicle Priority, identifies an authorised ambulance using a registered RFID tag and sends a priority request. The controller then completes yellow and all-red clearance before giving that road green, and returns to normal timing after the ambulance passes. The third module, Traffic Density-Based Signal Control, counts the vehicles waiting on each road with a camera and distributes green time accordingly, within minimum and maximum limits so no road is starved.

The controller follows a fixed priority order: safety interlock, then ambulance priority, then violation protection, then density timing. Amber, all-red and minimum green run on the signal controller itself, and an independent hardware conflict monitor with a watchdog blocks conflicting greens and falls back to a safe mode if the main logic fails. A digital twin, which is a simulation model of the junction with a live dashboard, mirrors the junction and compares timing policies before they are applied. The twin advises only, and all safety decisions stay on the local controller. Images are processed locally and evidence is saved only when a violation occurs.

## Key Features
- Early red-light warning based on the distance and speed of the approaching vehicle
- Violation evidence logging with image, time, approach road and signal state
- Dynamic all-red extension request to protect conflicting traffic
- Verified ambulance priority through authorised RFID tags, using a safe yellow, all-red and green sequence
- Density-based green timing with minimum and maximum limits for fairness
- Central controller with a fixed priority order (safety, ambulance, violation protection, density)
- Independent hardware conflict monitor and watchdog with a fail-safe fallback mode
- Digital twin dashboard and simulation for what-if testing of timing policies

## Technologies Used
- Languages: C/C++ (Arduino framework for ESP32 firmware), Python
- Computer vision: OpenCV, Ultralytics YOLO for vehicle detection, object tracking for vehicle counts
- Communication: MQTT (Mosquitto broker) between modules
- Simulation and digital twin: SUMO traffic simulator, Python-based live dashboard
- Hardware: ESP32 controller, RC522 RFID reader and tags, distance/speed sensor (radar or IR), USB camera, LED signal heads with driver or relay board, second microcontroller for the conflict monitor, buzzer and warning display

## Tools Used
- Visual Studio Code
- Arduino IDE / PlatformIO
- Git and GitHub
- SUMO and its traffic-control interface
- MQTT Explorer (message testing)
- Fritzing (circuit diagrams)
- draw.io (system block diagram)

## Team Members
| Name | Roll Number | Role |
|---------------|-------------|--------------------------------------------------------------|
| NIVETHA M | 7376241EC245 | Radar/IR stop-line sensing, warning hardware, violation prediction |
| KAPILAN K | 7376252IT210 | Vehicle detection, tracking, evidence capture, vehicle counts |
| POOVITHA T S | 7376241EC253 | RFID identification, authentication, emergency request logic |
| SABARIANANTHAN P | 7376252IT317 | Digital twin, dashboard, MQTT messaging, simulation scenarios |
| LAKSHITHA S | 7376241EE141 | Signal driver board, conflict monitor, fail-safe circuits, power |
| RITHANYA R B | 7376241EC275 | Central controller firmware, density-based green timing |

## How to Run
To be added
