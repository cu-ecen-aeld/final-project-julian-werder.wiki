# Schedule

Project board: [AESD CAN Logger board](https://github.com/users/julian-werder/projects/1)

Status key: ❌ Not started, ➕ In progress, 🔴 Blocked, ✔️ Complete

| Target Milestone | Status | Owner | Issue Link |
|---|---|---|---|
| Sprint 1 (2026-11-08) | ➕ | Julian | [Buy project hardware](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/1) |
| Sprint 1 (2026-11-08) | ❌ | Julian | [Add SocketCAN, vcan and can-utils to the QEMU image](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/2) |
| Sprint 1 (2026-11-08) | ❌ | Julian | [Capture frames in the canlog kernel module](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/3) |
| Sprint 1 (2026-11-08) | ➕ | Julian | [Boot a Buildroot image on the Raspberry Pi 3 B+](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/4) |
| Sprint 2 (2026-11-15) | ❌ | Julian | Bring up the CAN HAT as can0 |
| Sprint 2 (2026-11-15) | ➕ | Julian | Emulate the car CAN bus on the NUCLEO-H723ZG |
| Sprint 2 (2026-11-15) | ❌ | Julian | Log frames to the SD card with canlogd |
| Sprint 2 (2026-11-15) | ❌ | Julian | Load canlog and start canlogd at boot |
| Sprint 3 (2026-11-29) | ❌ | Julian | Stream frames to multiple TCP clients |
| Sprint 3 (2026-11-29) | ❌ | Julian | Add filter and statistics ioctls |
| Sprint 3 (2026-11-29) | ❌ | Julian | Measure frame loss under bus load |
| Sprint 3 (2026-11-29) | ❌ | Julian | Record the demo video |

## Blockers

- [#2](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/2) blocks
  [#3](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/3)
- [#1](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/1) blocks
  [#4](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/4)
- #1, #3 and #4 block the Sprint 2 hardware and logging work
- The Raspberry Pi 3 B+ is ordered and arrives 2026-11-16. The Buildroot setup for it is in `rpi/` and the image can
  be built before it arrives
- The NUCLEO-H723ZG emulator firmware builds; it still needs a CAN transceiver and a bench test
