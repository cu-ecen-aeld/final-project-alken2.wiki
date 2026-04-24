# Overview

This page details the result and footage of the TIC-80 Game Console AESD Final Project from Kenneth Alcineus

# Video Outline

See video: https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/keal1743_colorado_edu/IQDVGpnSRn8LQZCjVAXZ5rMKAfR-1GrgHIzv72rRk4i55gk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vHEiby

The video demonstrates:

- The functionality of the ST7789 LCD
- The TIC-80 program installed in /usr/bin

## Challenges

My most difficult challenges when implementing this project were:

- Patching the TIC-80 CMakeLists.txt to reroute tools unrelated to target system compilation to host build directory
- Selecting the right combination of ST7789 driver, device tree overlay, and device tree values in relation to Buildroot kernel
- Resolving conflict between TIC-80's vendor shared libraries and Buildroot packages, i.e. SDL2

## Lessons Learned

The most important topics I learned from this project were:

- When there is a tool within the CMakeList that the build runs during cross-compilation, ensure that such tool is built for the host architecture
- Verify phandles from the device tree of a live boot Buildroot system instead of relying on firmware to resolve addressed phandles at boot
- Handling shared libraries at compile time does not guarantee that software will run after a successful build; runtime libraries need to be accounted for as well