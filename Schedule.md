# Schedule

Project board: [AESD CAN Logger board](https://github.com/users/julian-werder/projects/1)

Status key: ❌ Not started, ➕ In progress, 🔴 Blocked, ✔️ Complete

| Target Milestone | Status | Owner | Issue Link |
|---|---|---|---|
| Sprint 1 (2026-11-08) | ✔️ | Julian | [Buy project hardware](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/1) |
| Sprint 1 (2026-11-08) | ✔️ | Julian | [Add SocketCAN, vcan and can-utils to the QEMU image](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/2) |
| Sprint 1 (2026-11-08) | ✔️ | Julian | [Capture frames in the canlog kernel module](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/3) |
| Sprint 1 (2026-11-08) | ✔️ | Julian | [Boot a Buildroot image on the Raspberry Pi 3 B+](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/4) |
| Sprint 2 (2026-11-15) | ✔️ | Julian | [Bring up the CAN HAT as can0](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/7) |
| Sprint 2 (2026-11-15) | 🔴 | Julian | [Emulate the car CAN bus on the NUCLEO-H723ZG](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/8) |
| Sprint 2 (2026-11-15) | ✔️ | Julian | [Log frames to the SD card with canlogd](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/5) |
| Sprint 2 (2026-11-15) | ✔️ | Julian | [Load canlog and start canlogd at boot](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/6) |
| Sprint 3 (2026-11-29) | ✔️ | Julian | [Add ID/mask filters and the canlogctl tool](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/9) |
| Sprint 3 (2026-11-29) | ✔️ | Julian | [Stream frames to multiple TCP clients](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/10) |
| Sprint 3 (2026-11-29) | ✔️ | Julian | [Burst mode on the emulator and the canloss loss test](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/11) |
| Sprint 3 (2026-11-29) | ✔️ | Julian | [Set the clock with NTP](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/12) |
| Sprint 3 (2026-11-29) | ✔️ | Julian | [CAN bootloader for the NUCLEO-H723ZG](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/14) |
| Sprint 3 (2026-11-29) | ✔️ | Julian | [canflash: flash the NUCLEO from the Pi](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/15) |
| Final demo (2026-12-02) | ✔️ | Julian | [Measure frame loss under bus load](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/13) |
| Final demo (2026-12-02) | 🔴 | Julian | [Reflash the emulator over CAN on the real bus](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/16) |
| Final demo (2026-12-02) | ➕ | Julian | [Record the demo video](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/17) |

## Blockers

- [#7](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/7): the CAN HAT went missing on hardware day (2026-12-02). The Pi now also brings up a USB slcan
  adapter as can0, so logging works on a real bus (I logged the FSAE car's bus in listen-only mode).
- [#8](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/8), [#16](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/16): the adapter I had only passes 29-bit frames, and the NUCLEO side still needs its
  transceiver board wired. The bootloader and canflash now support 29-bit IDs (`canflash -x`); the real-bus test
  waits on a bench bus with the HAT or an adapter that passes 11-bit frames.
- [#13](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/13): the loss test passes on vcan on the Pi (10000 of 10000 frames, 0 dropped); the table at real bus
  rates needs the same bench bus.
- [#17](https://github.com/cu-ecen-aeld/final-project-julian-werder/issues/17): the demo video is recorded after the class presentation, on vcan with fakenode standing in for the
  NUCLEO bootloader.
