# Overview
This page provides an overview of Jake's contribution to the AESD final project.

# Video Link

[Final Project Demo Video - jauy2310](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/jauy2310_colorado_edu/EV1vkiawDFRIrIkyjXCaxdgBkOApO7fmuom9nSvIGf6pCg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=1vjcIl)

# Video Outline
- Hardware Setup
- Buildroot Setup
- Modules Setup

# Challenges
- Device registration
- Hardware/Timing

# Lessons Learned
- Writing a kernel module from scratch
- Learning how to use buildroot to build a minimal Linux distro
- Working directly with hardware peripherals and how they interact with an operating system

# Future Work
- Finish debugging the timing issues (hopefully with the help of an oscope/signal analyzer)
- Add a text-based user interface (ncurses-based) to call write() and ioctl() on the driver's /dev interface
- Implement ioctl() and write() command-control functionality to control the LED patters