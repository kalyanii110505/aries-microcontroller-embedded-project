# Task 02 – Line Following Robot

- **Task ID:** 125
- **Platform:** MbedO
- **Runtime selection shown:** ARIES V2
- **Motor driver:** L298N
- **Status:** Partially tested; motor-control pin matching remains unresolved.

## Files
- `Code/Task_02_Line_Following_Robot.ino` – current sketch using the original task GPIO mapping.
- `Documentation/Task_02_Documentation.md` – mentor-format report.
- `Circuit_Screenshot/MbedO_Task_02_Final_Test.png` – latest simulator screenshot.

**Observed result:** Firmware runs and the Serial Monitor repeatedly shows `JUNCTION/STOP - Stopping` for the observed HIGH/HIGH sensor state. MbedO still warns that D12–D15 are used in code but have no matching circuit wiring. Motor movement has not been verified, so this task is not marked complete.
