# Schedule

Project board: [AESD CAN Logger board](https://github.com/users/julian-werder/projects/1)

Status key: ❌ Not started, ➕ In progress, 🔴 Blocked, ✔️ Complete

| Target Milestone | Status | Owner | Issue Link |
|---|---|---|---|
| Sprint 1 (2026-11-08) | ✔️ | Julian | [Buy project hardware](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/1) |
| Sprint 1 (2026-11-08) | ➕ | Julian | [Add SocketCAN, vcan and can-utils to the QEMU image](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/2) |
| Sprint 1 (2026-11-08) | ✔️ | Julian | [Capture frames in the canlog kernel module](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/3) |
| Sprint 1 (2026-11-08) | 🔴 | Julian | [Boot a Buildroot image on the Raspberry Pi 3 B+](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/4) |
| Sprint 2 (2026-11-15) | 🔴 | Julian | [Bring up the CAN HAT as can0](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/7) |
| Sprint 2 (2026-11-15) | ➕ | Julian | [Emulate the car CAN bus on the NUCLEO-H723ZG](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/8) |
| Sprint 2 (2026-11-15) | ➕ | Julian | [Log frames to the SD card with canlogd](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/5) |
| Sprint 2 (2026-11-15) | ➕ | Julian | [Load canlog and start canlogd at boot](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/6) |
| Sprint 3 (2026-11-29) | ❌ | Julian | Stream frames to multiple TCP clients |
| Sprint 3 (2026-11-29) | ❌ | Julian | Add filter and statistics ioctls |
| Sprint 3 (2026-11-29) | ❌ | Julian | Measure frame loss under bus load |
| Sprint 3 (2026-11-29) | ❌ | Julian | Record the demo video |

## Blockers

- [#2](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/2) blocked [#3](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/3) (done)
- [#4](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/4) is blocked: the Pi 3 B+ is here, but I don't have a microSD card to boot it yet. #4 blocks the Pi
  checks in [#5](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/5), [#6](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/6) and [#7](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/7)
- [#5](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/5) blocks [#6](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/6)
- [#7](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/7) blocks the end-to-end check in [#8](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/8)
- canlogd and its boot script (#5, #6) are done and tested in QEMU; they only need the check on the Pi
