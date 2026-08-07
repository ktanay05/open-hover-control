# Simulink Models

## hovercraft_rc_control.slx

Main manual RC hovercraft control model.

Features:
- FlySky iBUS decoding
- CH3 throttle
- CH4 yaw
- CH5 arm switch
- CH6 lift
- Differential thrust mixing
- Safety/arming logic
- 50 Hz PWM output for ESCs

Tested with:
- Raspberry Pi 5
- FlySky FS-iA6B
- UART device: `/dev/ttyAMA0`
