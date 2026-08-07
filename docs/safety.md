# Safety

This project controls ESCs and motors. Unexpected motor startup can cause injury or damage.

## Required Safety Practices

- Remove fans/props during software testing
- Secure the hovercraft during powered tests
- Use CH5 as an arm/disarm switch
- Keep throttle and lift low before arming
- Verify PWM output with an oscilloscope before connecting ESCs
- Keep battery disconnect accessible
- Test one ESC at a time
- Configure receiver failsafe

## Current Safety Logic

Outputs are forced to 1000 us when:

- Startup arming period is active
- CH5 arm switch is disarmed
- No valid iBUS frame has been received recently
- Arm latch is not enabled

## Receiver Failsafe Recommendation

| Channel | Failsafe |
|---:|---:|
| CH3 throttle | 1000 |
| CH4 yaw | 1500 |
| CH5 arm | 1000 |
| CH6 lift | 1000 |
