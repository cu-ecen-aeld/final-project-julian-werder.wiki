# CAN Logger Gateway and CAN Reflasher

## Overview

This project builds a CAN bus logger and firmware reflasher on a Raspberry Pi 3 Model B+ running a custom Buildroot
image. The main feature is reflashing: the Pi replaces the firmware of an STM32H723 node over the same CAN bus,
using a bootloader I wrote for the STM32 and a flashing tool on the Pi.

A kernel module receives every frame from the Linux CAN stack, timestamps it, and stores it in a ring buffer exposed
as a character device. A userspace daemon reads that device, writes the frames to a log file on the SD card, and
streams them to network clients over TCP. The logger also records the flashing traffic, so a firmware update can be
checked afterwards.

The motivation is my work on the CU Boulder FSAE electric vehicle team. Our vehicle control and battery firmware
communicate over CAN, and a small logger that can be left on the bus makes that traffic much easier to debug. Being able
to update a node's firmware over the bus means not opening the car to plug in a debugger. This project stays on a bench
node and does not use any vehicle code.

### Goals

- Reflash the STM32H723 node's firmware from the Pi over the CAN bus, with my own bootloader that can't overwrite
  itself and never starts a corrupted image
- Receive CAN frames on real hardware through SocketCAN
- Capture frames in my own kernel module, with no frames lost silently (dropped frames are counted)
- Log frames to the SD card
- Stream live frames to more than one TCP client at a time
- Build everything into a Buildroot image that starts the logger at boot

### Block Diagram

```mermaid
flowchart LR
    subgraph bus["CAN bus, 500 kbit/s, 120 ohm termination at both ends"]
        node["NUCLEO-H723ZG with CAN transceiver<br/>bootloader (sector 0) + car CAN bus emulator"]
    end

    subgraph pi["Raspberry Pi 3 Model B+ (1GB)"]
        hat["RS485 CAN HAT (MCP2515 + SN65HVD230)<br/>or a USB slcan adapter"]
        mcp["mcp251x or slcan driver<br/>can0 (SocketCAN)"]
        mod["canlog kernel module<br/>ring buffer, /dev/canlog"]
        daemon["canlogd daemon"]
        flash["canflash tool"]
        sd["SD card log file"]
        eth["Ethernet"]
    end

    client["Laptop TCP client"]

    node <-->|"CAN high / CAN low"| hat
    hat -->|"SPI0 + interrupt on GPIO25"| mcp
    mcp -->|"can_rx_register callback"| mod
    flash -->|"raw CAN socket, IDs 0x700-0x78F"| mcp
    mod -->|"read / poll / ioctl"| daemon
    daemon --> sd
    daemon --> eth
    eth -->|"TCP port 9000"| client
```

## Target Build System

This project uses [Buildroot](https://github.com/buildroot/buildroot), starting from the Raspberry Pi 3 64-bit
configuration and the Buildroot setup used in the course assignments.

## Hardware Platform

- Raspberry Pi 3 Model B+ (1GB) with a 5V 2.5A micro-USB power supply
- [Waveshare RS485 CAN HAT](https://www.waveshare.com/rs485-can-hat.htm) (MCP2515 CAN controller, SN65HVD230
  transceiver, 3.3V logic), connected over SPI
- Fallback: a USB CAN adapter that speaks slcan (kernel `cdc-acm` + `slcan` drivers, `slcand`). `S40can` uses it
  when the HAT doesn't probe, and it comes up as the same can0
- NUCLEO-H723ZG with a 3.3V CAN transceiver, emulating a car's CAN bus as the test traffic source and running
  the CAN bootloader

The course
[Raspberry Pi Hardware Support](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)
page covers the Pi 3, and its `hw-rpi` branch builds a 32-bit image with `raspberrypi3_defconfig`. This project
uses the same board but builds a 64-bit image from Buildroot's
[raspberrypi3_64_defconfig](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi3_64_defconfig),
so it matches the aarch64 setup used in the course assignments.

The HAT is not on the supported hardware list, but it only needs the Pi's SPI bus on the 40-pin header. It is
supported by the mainline mcp251x driver and the Raspberry Pi
[mcp2515-can0 device tree overlay](https://github.com/raspberrypi/linux/blob/rpi-6.12.y/arch/arm/boot/dts/overlays/mcp2515-can0-overlay.dts).

The Pi boots the custom Buildroot image from an SD card. The canlog module and canlogd daemon are added as Buildroot
packages, the same way the assignment code was packaged.

### Hardware Connections

- The HAT plugs into the Pi's 40-pin header and uses SPI0 with GPIO25 as the interrupt
- CAN high and CAN low run between the HAT and the transceiver on the NUCLEO-H723ZG
- The two boards share a ground, and the bus has a 120 ohm terminator at each end
- The Pi connects to the laptop over Ethernet

### Hardware Day (2026-12-02)

- The CAN HAT went missing, so I added the USB slcan adapter fallback above. canlog, canlogd and canflash didn't
  change, since the adapter is still can0.
- With the adapter in listen-only mode the Pi logged the FSAE car's CAN bus at 500 kbit/s with 0 errors and 0 dropped
  frames.
- The adapter only passes 29-bit frames. The bootloader now answers in whichever ID format the host used,
  `canflash -x` sends 29-bit IDs, and an `EMU_CAR_BUS` build of the emulator sends only its version frame, for a
  bus that already has real traffic.
- The NUCLEO to Pi test on a real bus is still open (the NUCLEO side needs its transceiver board), so the demo runs
  on vcan as can0 with `fakenode` standing in for the bootloader: filters, two TCP clients, the loss test (10000 of
  10000 frames, 0 dropped) and canflash all pass on the Pi. The demo script is `rpi/demo/demo.sh`.

## Open Source Projects Used

- [Buildroot](https://github.com/buildroot/buildroot) `raspberrypi3_64_defconfig` and
  [Raspberry Pi Linux kernel](https://github.com/raspberrypi/linux)
- [SocketCAN](https://www.kernel.org/doc/html/latest/networking/can.html), the Linux CAN subsystem, including the
  mcp251x and vcan drivers
- [can-utils](https://github.com/linux-can/can-utils) for `cansend`, `candump` and `cangen`, used for test and bring-up

## Previously Discussed Content

- **Buildroot packaging and init scripts:** the image, packages, and startup scripts follow Assignments 4 and 5
- **Character drivers:** `/dev/canlog` follows the `aesdchar` driver from Assignments 8 and 9
- **Circular buffers:** the kernel ring buffer starts from the Assignment 7 and 8 circular buffer work
- **ioctl:** filter and statistics controls follow the ioctl work from Assignment 9
- **Sockets and threads:** `canlogd` builds on the multithreaded `aesdsocket` server from Assignments 5 and 6
- **Kernel time and memory allocation:** frames are timestamped in the module, and the buffer is allocated with the
  kernel allocators covered in lecture
- **Concurrency:** the ring buffer is shared between the receive path and readers, and needs locking

## New Content

- **CAN and SocketCAN:** the CAN protocol, bit timing setup, and the Linux CAN network stack
- **In-kernel CAN receive:** using `can_rx_register()` from a module. The callback runs in softirq context, so it
  cannot sleep and needs a spinlock instead of the mutex used in Assignment 8
- **Blocking read and poll:** readers sleep on a wait queue until frames arrive
- **Device tree overlays and SPI:** enabling the MCP2515 on a real board with the right oscillator and interrupt
- **Real hardware deployment:** booting a Buildroot image from an SD card instead of QEMU
- **Throughput testing:** measuring frame loss at high bus load
- **STM32 bootloader:** flash sector erase and 256-bit flash word programming on the H723, relocating the app's
  vector table to 0x08020000, and handing over from the bootloader to the app (resetting clocks, interrupts, stack
  pointer)
- **My own flashing protocol over classic CAN:** acknowledged 32-byte writes, safe retries, CRC-32 check before the
  app is marked valid. ST's ROM bootloader only speaks CAN FD, which the MCP2515 can't do

## Source Code Organization

Everything is in one repository,
[final-project-julian-werder](https://github.com/cu-ecen-aeld/final-project-julian-werder), split by board:
- **Build system repository:** `rpi/` holds the `buildroot` submodule, `base_external` (defconfig, packages, rootfs
  overlay, init scripts) and the build scripts from the course assignments
- **Source code repository:** the same repository. `rpi/canlog` (kernel module), `rpi/canlogd` (daemon) and the TCP
  client live next to the build system, and `stm32/` holds the NUCLEO-H723ZG car CAN bus emulator firmware.
  `stm32/bootloader/` holds the bootloader, `common/blproto/` the flashing protocol (shared by the bootloader, the Pi
  tool and its tests) and `rpi/canflash/` the Pi flashing tool
- The canlog, canlogd and canflash Buildroot packages build straight from `rpi/` with `SITE_METHOD = local`, so the
  image always uses the code in the same commit
- **Project board:** [AESD CAN Logger board](https://github.com/users/julian-werder/projects/1), hosted by the
  empty [aesd-can-logger-project](https://github.com/julian-werder/aesd-can-logger-project) repository

## Group Overview

### Team Project Members

- Julian Werder: single-member project, responsible for hardware, kernel driver, userspace, and build work

## Schedule Page

[Schedule](Schedule)

## Shared Material

This project is not being used with another course. It does not use material from previous semesters or other students'
projects. The NUCLEO-H723ZG emulator reuses the STM32 platform setup from my own FSAE vehicle control unit firmware (the
STM32CubeMX generated HAL, FreeRTOS and CMake project files, plus a non-blocking debug log helper). Its CAN messages and
traffic model are written for this project and it contains no vehicle control logic. The bootloader and flashing
protocol are written for this project.

## Student Video Demos

- [Julian Werder Final Project Video](Julian-Werder-Final-Project-Video)

## Future Work

- Bench bus test with the HAT or an adapter that passes 11-bit frames: loss table at real bus rates and
  reflash timing
- Put the bootloader on the FSAE car's real CAN bus: get the car's ID map first, pick IDs that don't clash, and flash
  more than one node
- Signed images, so only my firmware can be flashed
- Write-protect the bootloader sector with the option bytes
