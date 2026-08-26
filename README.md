# embedded-lab

An ongoing embedded-systems lab notebook, built software-only while waiting on physical hardware (Arduino/ESP32, Raspberry Pi 4). Each subfolder is a separate learning track with its own notes and log of what actually happened, including what broke.

## Tracks

- [`freertos-posix/`](freertos-posix/) — FreeRTOS scheduler internals (tasks, priorities, queues, timers) using the official POSIX simulator port, run as a normal Linux process.
- [`buildroot-qemu/`](buildroot-qemu/) — Building a minimal embedded Linux image with Buildroot and booting it under QEMU's ARM Versatile Express emulation.
