# OpenHoverControl

OpenHoverControl is an open-source MATLAB/Simulink/Python framework for hovercraft modeling, RC control, control design, sensor integration, machine learning experiments, and Raspberry Pi deployment.

The current working example implements a Raspberry Pi-based RC control system using a FlySky iBUS receiver, Simulink-based channel decoding, safety/arming logic, differential thrust mixing, lift control, and ESC-compatible PWM output.

Although the project is being developed for a hovercraft, the software architecture is modular and can be adapted to other robotic vehicles such as boats, airboats, rovers, differential-drive robots, and experimental test platforms.

---

## Project Goals

- Build an open and modular hovercraft control platform
- Support MATLAB and Simulink-based modeling and control design
- Support Python-based data analysis and ML workflows
- Interface RC receivers using FlySky iBUS serial input
- Generate safe ESC-compatible PWM outputs from Raspberry Pi
- Provide reusable subsystems for mixers, safety logic, sensors, and controllers
- Enable future autonomous and learning-based control experiments

---

## Current Features

- FlySky iBUS serial decoding in Simulink
- Raspberry Pi 5 hardware support
- CH3 throttle, CH4 yaw, CH5 arm switch, CH6 lift channel mapping
- Differential thrust mixer for hovercraft
- Lift motor control
- Startup arming delay
- Arm/disarm logic
- Basic receiver/iBUS failsafe handling
- ESC PWM output at 50 Hz
- Oscilloscope-tested PWM outputs
- Modular structure for future sensor/controller integration

---

## System Architecture

```text
FlySky iBUS Receiver
        ↓
Raspberry Pi UART
        ↓
Simulink Serial Read
        ↓
iBUS Decoder
        ↓
RC Channel Mapping
        ↓
Mixer / Control Logic
        ↓
Safety and Arming Logic
        ↓
PWM Duty Conversion
        ↓
Raspberry Pi PWM Outputs
        ↓
ESCs / Motors
