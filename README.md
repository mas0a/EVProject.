# Precision Electric Vehicle

## Project Overview

The Precision Electric Vehicle is a custom-built, motorized vehicle designed to travel a specified distance as accurately and consistently as possible. Inspired by the Science Olympiad Electric Vehicle event, this project focuses on precision, repeatability, and mechanical reliability rather than raw speed.

The vehicle combines custom CAD, 3D-printed components, carbon fiber construction, a belt-driven drivetrain, dual encoder feedback, and an Arduino-based control system.

After developing an initial prototype, I completed a major redesign for the 2026–2027 Science Olympiad season. This involved reworking the chassis, drivetrain layout, steering, electronics mounting, and overall mechanical design.

The vehicle is now assembled and operational, with the current focus on refining the control system and improving distance accuracy through repeated testing.

---

## Why I Built This Project

I first became interested in this type of system after watching videos of Science Olympiad Electric Vehicle builds and competitions. What stood out to me was how small mechanical details and software decisions could significantly impact accuracy over a relatively long distance.

I chose this project because it challenges me to develop skills across several areas of engineering:

- CAD modeling and mechanical design
- Lightweight structural construction
- Mechanical transmission using belts and pulleys
- Rotary encoder feedback and distance measurement
- Motor control and embedded programming
- Iterative prototyping, testing, and calibration

This project is meant to be educational first, while still developing into a functional and competition-ready vehicle.

---

## System Design

### Mechanical Design

The vehicle uses a combination of carbon fiber structural components and custom 3D-printed parts to balance stiffness, weight, and ease of assembly.

Carbon fiber tubes and rods form the main structural members of the chassis. The redesigned assembly uses a more integrated layout, with dedicated mounting locations for the drivetrain, electronics, battery, and steering components.

The vehicle uses BaneBots T81 wheels and hubs, supported by a custom-designed frame. Power is transmitted through a GT2 timing belt and pulley system.

A belt-driven drivetrain was chosen because:

- GT2 belts provide consistent power transmission.
- Belt tension can be adjusted through the motor mounting system.
- The system is relatively quiet and forgiving during testing.
- The drivetrain is easier to modify than a more complicated gear arrangement.

The redesigned vehicle also incorporates several mechanical improvements:

- Dedicated battery tray
- Redesigned bottle pusher
- Heat-set inserts for stronger, reusable threaded connections
- Stopper blocks for consistent mechanical positioning
- Refined component mounting and clearances
- Updated steering mechanism with adjustable positioning

The design is modeled in Onshape, with 3D-printed components used alongside carbon fiber and off-the-shelf hardware.

### Steering System

The steering mechanism has gone through multiple iterations during development. An early version explored a caliper-based adjustment system, with the goal of providing precise and repeatable steering adjustments.

The steering design has since been amended and integrated into the redesigned vehicle. Its purpose is to make alignment and directional adjustments more controlled and repeatable during setup and testing.

### Drive System

The vehicle is powered by a JGB37-520 DC gear motor. The motor provides a balance of torque and speed suitable for controlled acceleration and deceleration.

Power is transferred through a GT2 timing belt and pulley system. The drivetrain is designed to provide reliable mechanical power transmission while allowing adjustments to belt tension and alignment.

### Electronics and Wiring

The electronics are centered around an Arduino microcontroller, which handles motor control and encoder feedback.

The main components include:

- Arduino microcontroller
- JGB37-520 DC gear motor
- L298N motor driver
- Primary motor encoder
- Secondary 600 P/R rotary encoder
- Battery power system
- Start button and associated wiring

The dual-encoder setup provides additional feedback for monitoring vehicle movement. This gives the control system more information to work with when calculating distance and tuning the vehicle's performance.

The wiring is routed throughout the chassis with consideration for limited space, accessibility, and reliability.

---

## Software and Control Logic

The control system is based on distance feedback rather than simply running the motor for a predetermined amount of time.

The Arduino code handles motor operation and uses encoder readings to estimate the vehicle's movement.

Key control features include:

- Encoder-based distance calculation
- Configurable target distance
- Controlled acceleration at startup
- Gradual deceleration as the vehicle approaches its target
- Motor braking when the target distance is reached
- Feedback-based adjustments to improve repeatability

Distance is calculated by converting encoder pulses into rotational movement and then into linear distance using wheel circumference and drivetrain geometry.

Using encoder feedback allows the vehicle to respond to actual movement instead of relying entirely on elapsed time. This is particularly important when conditions such as battery voltage, friction, or mechanical resistance change.

The code has gone through multiple iterations throughout development. A new version was implemented alongside the redesigned vehicle, and the vehicle is now successfully running under its own power.

The current focus is tuning the control parameters, improving distance calculations, and testing the vehicle repeatedly to achieve more consistent results.

**Code written with assistance from AI and online resources.**

---

## Current Build Status

### Completed

- Initial CAD development and major redesign for the 2026–2027 season
- Carbon fiber chassis construction
- Drivetrain and wheel assembly
- GT2 belt and pulley installation
- Battery tray and component mounting
- Heat-set insert installation
- Mechanical stopper blocks
- Updated steering mechanism
- Electronics installation and wiring
- Dual-encoder setup
- Arduino motor control code
- First successful powered runs

### In Progress

- Refining encoder-based distance calculations
- Tuning acceleration and deceleration
- Improving distance accuracy
- Repeatability testing over multiple runs
- Final mechanical adjustments and calibration

### Future Goals

- Improve overall distance consistency
- Optimize control parameters for competition
- Complete extensive testing under different conditions
- Finalize the vehicle's competition setup

---

## CAD and Documentation

**Onshape CAD:** [View the vehicle design](https://cad.onshape.com/documents/0899da7c23575477eb773838/w/f25f84077964162e47d1358d/e/b09357c6bb2b2b7cb2b73f4b)

### Vehicle Photos

<img width="717" height="491" alt="Vehicle CAD" src="https://github.com/user-attachments/assets/84e45fde-fdce-4e9d-9168-2bec62b5a7b8" />

![Vehicle](https://github.com/user-attachments/assets/8045c88b-fc4b-4264-ade2-a38bcde1b4a0)


<img width="2121" height="1475" alt="image" src="https://github.com/user-attachments/assets/0023452b-e52b-4911-a36a-6eb2ade6372d" />



### Wiring Diagram

<img width="1009" height="754" alt="Wiring diagram" src="https://github.com/user-attachments/assets/2ec71202-5ee3-41a4-81d9-ef2a1c99e7b6" />

### First Successful Run

[Watch the vehicle running](https://drive.google.com/file/d/1a4HCvbg-Dk2I-9-ywsfdZOPbya-2asB-/view)

---

## Bill of Materials

The following table lists the main components used in the vehicle. Some components were purchased during the original prototype stage and carried over into the redesigned build.

| Component | Quantity | Notes |
|---|---:|---|
| 7 mm Carbon Fiber Tubes | 5 | Original structural material |
| 5 mm Carbon Fiber Tubes | 5 | Additional chassis structure |
| 6 mm Carbon Fiber Rods | 3 | Structural components |
| 4 mm Carbon Fiber Rods | 5 | Structural components |
| BaneBots T81 Wheels | 6 | 2-inch, 40A wheels |
| BaneBots T81 Hubs | 6 | 6 mm shaft hubs |
| JGB37-520 DC Gear Motor | 2 | Encoder-equipped motors purchased |
| 600 P/R Rotary Encoder | 1 | Additional encoder |
| L298N Motor Driver | 1 | Motor control |
| GT2 Timing Belts | 1 set | Belt-driven drivetrain |
| GT2 Timing Belt Pulleys | 1 set | Drivetrain transmission |
| 12V Battery Packs | 2 | Tenergy rechargeable battery packs |
| Long Battery Holder | 1 | Battery mounting and organization |
| Barska 4X Scope | 1 | Vehicle aiming/alignment |

*Quantities reflect purchased components where identifiable. Not every purchased component is necessarily installed simultaneously in the final configuration.*
