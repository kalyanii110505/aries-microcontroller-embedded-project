# Task 02 – Line Following Robot (Task ID: 125)

## 1. Index
02

## 2. Title
Line Following Robot

## 3. What I Learned
- IR reflective sensors distinguish dark and light surfaces by reflected infrared light.
- The microcontroller reads left and right sensor digital outputs.
- Two sensor states select forward, left correction, right correction, or stop behaviour.
- The L298N dual H-bridge controls the direction of two DC motors.
- Firmware GPIO assignments must match circuit wiring and the simulator's pin model.

## 4. Code
The current sketch is in `Code/Task_02_Line_Following_Robot.ino`.

| Signal | GPIO |
|---|---:|
| Left IR sensor output | D9 |
| Right IR sensor output | D8 |
| L298N IN1 | D14 |
| L298N IN2 | D15 |
| L298N IN3 | D13 |
| L298N IN4 | D12 |

## 5. Alternate Try
An alternate mapping was tested: IN1→D4, IN2→D5, IN3→D6, IN4→D7. MbedO showed equivalent “used in code but nothing in the circuit is wired to it” warnings for D4–D7. The original task mapping was restored.

## 6. Error Faced
MbedO warned that D12, D13, D14 and D15 were used in firmware but no matching circuit connection was detected.

## 7. Type of Error
Simulator circuit-to-code pin-mapping / connection-validation warning. This warning alone does not prove a C++ compilation error or a hardware defect.

## 8. How I Tried to Rectify It
- Rechecked the L298N control-pin mapping.
- Tried the alternate D4–D7 mapping.
- Observed the same class of warnings.
- Restored the official task mapping: IN1→D14, IN2→D15, IN3→D13, IN4→D12.
- Kept the IR sensor inputs on D9 and D8.

**Still unresolved:** inspect and reconnect the L298N IN1–IN4 wire endpoints so the simulator recognizes the GPIO connections, then repeat motor tests. Do not mark the warning as fixed yet.

## 9. MbedO Simulation Errors / Observations
- Firmware entered the Running state.
- Serial Monitor repeatedly displayed `JUNCTION/STOP - Stopping` in the captured run.
- The Used Pins panel identified D8 and D9 as IR Sensor inputs.
- MbedO continued to warn for D12–D15: “used in code but nothing in the circuit is wired to it.”
- Motor movement was not confirmed.

The captured run confirms firmware execution and serial output only; it does not confirm successful L298N motor control.

## 10. Circuit Diagram Screenshot
See `Circuit_Screenshot/MbedO_Task_02_Final_Test.png`.

## Test Status
**Partially tested – not fully verified.**

### Verified
- Firmware runs in MbedO.
- D8 and D9 are identified as IR sensor inputs.
- Serial Monitor output is visible.

### Not verified
- L298N IN1–IN4 circuit recognition.
- Motor forward/left/right movement.
- Complete line-following behaviour.

## Submission Note
This report records the observed simulator behaviour without claiming that the motor-control issue is fixed. Resolve the pin-mapping warnings and retest motor movement before marking the task complete.
