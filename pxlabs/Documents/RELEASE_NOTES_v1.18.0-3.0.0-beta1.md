# PXLABS PX4 firmware v1.18.0-3.0.0-beta1 — Release Notes

| Item | Value |
|---|---|
| Tag | `v1.18.0-3.0.0-beta1` (on branch `pxlabs-v1.18.0-dev`) |
| Date | 2026-12-25 |
| Status | **BETA — builds, NOT YET TESTED ON HARDWARE. Do not drive or fly with it.** |
| Upstream base | PX4 v1.18.0 final (`935addf1d6b`) |
| Board | NXP FMU-V6XRT, target `px4_fmu-v6xrt_default` |
| Compiler | GCC arm-none-eabi 9.3.1 (newer versions cause boot failures on this board) |
| Shown in G-Control / QGC | Firmware Version `1.18.0` with the mark beta; Custom Fw. Ver. `3.0.0` |
| Previous release | `v1.17.0-2.1.0` |

## Files

Built from the tag (commit `f2ecd9595f1`, `git_identity` = `v1.18.0-3.0.0-beta1`); in `pxlabs/PXLabs_Firmware/v1.18.0-3.0.0-beta1/` and at the GitHub release.

| File | SHA-256 |
|---|---|
| `px4_fmu-v6xrt_default.px4` | `15f91cdc9d1d70a177d0b8d7796b62303d0335ea84175955c324df87aa745dc6` |
| `px4_fmu-v6xrt_default.bin` | `a476f13330e865a183099af18224c768c65a0fee5a6ef47217572851ea4839d9` |

Memory: flash 62.12 %, ITCM 84.46 %, SRAM 5.75 %.

## 1 What is in it

| Item | Source |
|---|---|
| PX4 v1.18.0 final | upstream |
| FlexSPI read strobe calibration, the hard-fault fix (#28141) | upstream (commit `ab86cd9dab2`), no longer carried by us |
| FRAM multi-block write fix (#28127) | upstream, no longer carried by us |
| `/fmu/out/input_rc` | upstream, no longer carried by us |
| V6XRT sensor map: ICM42688P on SPI1, ICM45686 on SPI2 (R10), BMI088 on SPI3 (R12), BMM350, IST8310 off | PXLABS |
| Optical flow, Ackermann and differential rover modules in the default build | PXLABS |
| `/fmu/out/esc_status`, `rover_throttle_setpoint`, `rover_steering_setpoint` | PXLABS |

## 2 What is NOT in it

- Rover collision prevention. It is on branch `pxlabs-v1.18.0-collision` and is not tested.
- A fix for the message `Accelerometer sensor #N failure: Timeout`. The cause is open; no known fix was found in 1.18.0.

## 3 Before flashing

> **CAUTION:** Messages between PX4 and ROS 2 changed between 1.17 and 1.18: `EscStatus` (8 to 12 ESCs, flags 8 to 16 bit, `esc_address`
> removed, `motor_temperature` added), `RegisterExtComponent*`, `ArmingCheckReply`, `ConfigOverrides`, `VehicleStatus`.
> With companion software for 1.17, AutoNav, wheel odometry and the disarm guard can fail.

| Step | Action |
|---|---|
| 1 | Rebuild the companion software on BOTH computers with `px4_msgs` and `px4-ros2-interface-lib` for 1.18; keep the 1.17 install |
| 2 | Save all parameters of the vehicle to a file |
| 3 | Keep the 1.17 firmware at hand: `pxlabs/PXLabs_Firmware/px4_fmu-v6xrt_default.px4` |
| 4 | Lift the wheels off the ground, or use a spare board first |

## 4 Install

QGC or G-Control: Vehicle Setup → Firmware → connect the board by USB → Advanced → Custom firmware file → the `.px4` of this version.

## 5 Acceptance checklist (all open)

| # | Check | Result |
|---|---|---|
| 1 | `ver all` shows this tag's commit; Custom Fw. Ver. shows `3.0.0` | |
| 2 | Three IMUs, magnetometer, both barometers and both power monitors run (`sensors status`, `work_queue status`) | |
| 3 | Parameters compared with the saved file | |
| 4 | RC, kill switch, disarm: wheels off the ground | |
| 5 | All four ESCs online; wheel directions correct; `/fmu/out/esc_status` right on the companion | |
| 6 | AutoNav registration and disarm guard, disarmed first | |
| 7 | 8 h without a hard fault or restart | |
| 8 | Floor drive by hand, then AutoNav | |

After all are passed: release branch `pxlabs-v1.18.0-3.0.0` and tag `v1.18.0-3.0.0`.

## 6 Back to 1.17

Flash the 1.17 `.px4`, load the saved parameters, start the 1.17 install on both companion computers.

> **NOTE:** The released 1.17 firmware shows Custom Fw. Ver. `2.0.0`, not `2.1.0`: it was built before the tag `v1.17.0-2.1.0` was made.
> Identify it by its commit, `860013bab7`.
