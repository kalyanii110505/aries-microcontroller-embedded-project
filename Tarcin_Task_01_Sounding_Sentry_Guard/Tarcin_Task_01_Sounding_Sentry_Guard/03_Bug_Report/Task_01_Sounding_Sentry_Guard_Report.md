# Tarcin Robotics Internship — Task 01: Sounding Sentry Guard
**Task reference:** Aries Advanced, Task 141  
**Board/runtime shown:** VEGA ARIES v2 / THEJAS32 browser runtime  
**Simulator:** MbedO (`mbedo-dev.tarcin.in`)  
**Status:** Partially tested — NOT COMPLETE

## Objective
Create an intrusion-alert system using an HC-SR04 ultrasonic sensor, PIR motion sensor, buzzer and 16x2 I2C LCD. The buzzer should activate when motion is detected or an object is closer than 50 cm. Otherwise, the system should show a secure state.

## Components and pin assignments from the supplied sketch
| Component signal | Pin |
|---|---:|
| HC-SR04 TRIG | D14 |
| HC-SR04 ECHO | D15 |
| PIR output | D17 |
| Buzzer | D12 |
| LCD | I2C via `Wire` |

Verify these assignments against the official task circuit and board pin map before hardware deployment.

## Working principle
1. The controller sends a trigger pulse to the HC-SR04.
2. The sensor returns an ECHO pulse whose duration represents sound travel time.
3. The code converts pulse duration to distance in centimetres.
4. The PIR sensor is read for motion.
5. If PIR is HIGH or distance is 1–49 cm, the buzzer turns ON and alert text is sent to the LCD/Serial Monitor.
6. Otherwise, the buzzer turns OFF and secure status is displayed.

## Source code
The original sketch supplied for the task is preserved at:
`01_Source_Code/sounding_sentry_guard_original.ino`

This is the original code, not a verified working build.

## Simulation observations
The attached screenshot shows the MbedO workspace with the VEGA ARIES v2 board, HC-SR04, PIR sensor, buzzer and I2C LCD connected. Earlier Serial Monitor output included:
- `ALARM - Intruder Detected! Distance: 0 cm | Motion: 1`
- `Secure - Distance: 0 cm | Motion: 0`

The PIR simulator control was toggled and the displayed motion state changed. A distance value of 31 cm was visible in the HC-SR04 component control in a separate observation, but the integrated sketch continued to report 0 cm. End-to-end ultrasonic measurement is therefore not verified.

## Errors encountered
### 1. Floating-point support
Runtime error:
`No floating point support for riscv32`

The original distance calculation uses `duration * 0.034 / 2`. The tested ARIES browser runtime reported that floating-point support was unavailable.

### 2. Unsupported Arduino timing and pulse functions
Runtime errors:
- `undefined symbol 'delayMicroseconds'`
- `undefined symbol 'pulseIn'`

These functions were not available in the tested browser-side ARIES runtime. This indicates a runtime/API compatibility issue; it does not by itself prove that the sensor or wiring is faulty.

### 3. Unsupported component warning
The simulator also emitted:
`Component ... is unsupported in this runtime. It will not execute.`

The exact component represented by the generated identifier has not been conclusively identified from the screenshot, so this warning is not attributed to a particular sensor.

## Troubleshooting attempted
- Checked the circuit in the MbedO canvas.
- Ran the integrated sketch and observed Serial Monitor output.
- Toggled the PIR simulator control and observed the motion state change.
- Tested the HC-SR04 separately.
- Tried integer distance conversion to avoid floating-point arithmetic.
- The isolated test still failed because `delayMicroseconds()` and `pulseIn()` were undefined in the runtime.

## Results summary
| Feature | Evidence/status |
|---|---|
| Serial Monitor | Output observed in integrated run |
| PIR simulated state | Changed when simulator motion control was toggled |
| Buzzer indication | Appeared active during simulated alarm state |
| LCD text rendering | Component present; correct text not conclusively verified |
| Ultrasonic distance | Not verified; integrated output remained 0 cm |
| Isolated HC-SR04 build | Failed on unsupported functions |

**Overall: NOT COMPLETE.** Some simulator interactions were observed, but ultrasonic measurement and a clean reproducible build remain unresolved.

## Next actions
1. Ask the Tarcin mentor which pulse timing and measurement APIs are supported by the current ARIES v2 browser runtime.
2. Check the MbedO Developer Guide and official task source for supported alternatives.
3. Confirm whether the HC-SR04 simulator component requires a special API or configuration.
4. Test the ultrasonic sensor independently using documented supported APIs.
5. Re-test the integrated project and capture clean Build output, changing distance readings, PIR ON/OFF behavior, buzzer state and LCD output.
6. Mark the task complete only after these checks pass.

## Questions for mentor
- What replaces `pulseIn()` in the ARIES v2 browser runtime?
- What replaces `delayMicroseconds()`?
- Does the HC-SR04 simulation component require a special API/configuration?
- Is this task supported on the current runtime, or is another board/runtime version required?

## Evidence
`02_Circuit_Screenshots/mbedo_sounding_sentry_guard.png` contains the screenshot supplied by the trainee.

**Integrity note:** This report records only observed results and errors. It does not claim the project is fully working or that unverified fixes have been applied.
