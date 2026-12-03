# Overview

This page gives an overview of my contribution to the AESD final project
[CAN Logger Gateway and CAN Reflasher](Project-Overview). It's an individual project, so it covers all of it: the
Buildroot image for the Raspberry Pi 3 B+, the `canlog` kernel module, the `canlogd` daemon, the STM32H723 CAN
bootloader, the `canflash` tool, and the `cdapd` adapter bridge.

# Video Outline
See [the demo video](https://drive.google.com/file/d/1Nn2jxj5zZz-K5c63eoJgHpyoQMiMWKNY/view?usp=sharing)

The video demonstrates (about 5 minutes):
* The design: block diagram, what runs on the Pi and what runs on the NUCLEO
* Everything starts at boot on the Pi: `canlog` module loaded, `canlogd` running, `cdapd` bridging the CANdapter
* Logging: CAN frames go through the kernel module's ring buffer into `canlogd`, to the SD card log and to two TCP
  clients at once, plus the runtime ID filter and the 10,000-frame loss test (no frames lost)
* The bootloader: sector 0 of the STM32H723, the CAN protocol (HELLO, ERASE, WRITE, VERIFY, RUN), the image CRC, and
  why it never starts a broken image
* Live reflash of the NUCLEO on the FSAE car's CAN bus from the Pi: the roll hoop lights go from green blinking
  (app v1) to red and green alternating (app v2) in under a minute, with damaged words refused and resent

## Challenges
My most difficult challenges when implementing this project were:
* Getting a CAN interface on the Pi: the MCP2515 HAT wouldn't probe, so I added a USB slcan adapter as a fallback,
  and then the adapter that works on the car's bus (an Ewert CANdapter) turned out to speak its own dialect that Linux
  slcan can't parse, on a kernel without the FTDI serial driver. I wrote `cdapd`, which drives the adapter straight
  through usbfs and bridges it to a vcan interface, so the logger and `canflash` work unchanged.
* The car's bus runs about 1,800 frames/s, and at that load the adapter damaged about half of all 32-byte flash words
  on the way. Flash can only be written once per word, so at first a single bad word meant erasing and starting over.
  I added a checked WRITE: every word carries its own CRC, the bootloader refuses a damaged word before it touches
  flash, and only that word gets resent. I also moved the reflash IDs to the lowest IDs on the bus so they always win
  arbitration.
* A timing race in the bootloader handshake: the tool took the bootloader's boot announce as "ready", but the
  bootloader only stays if a HELLO reaches it in its 200 ms window, so it sometimes started the app again and the
  ERASE went nowhere. The fix was to wait for an actual HELLO reply.
* Keeping a live demo under 10 minutes: the full 50 KB app took about 45 minutes at the adapter's error rate, so I
  wrote a 740-byte register-level demo app that reflashes in under a minute.

## Lessons Learned
The most important topics I learned from this project were:
* Don't trust the transport: check integrity end to end at the smallest unit you can retry (one flash word), not
  just once for the whole image.
* Measure where the time goes before optimizing: about 95% of the flash time went into recovering from adapter
  errors, not into sending data.
* Test against fakes that misbehave the way the real hardware does (refused frames, lost ACKs, damaged data), and
  read the result back from the hardware (SWD read-back) instead of trusting the tool's output.
* Kernel module design: a ring buffer shared between interrupt-time CAN callbacks and readers, `poll` and `ioctl`
  support, and counting dropped frames instead of losing them silently.
* Building a complete Buildroot image with my own packages, kernel config fragments and init scripts, so the whole
  system comes up at boot.
