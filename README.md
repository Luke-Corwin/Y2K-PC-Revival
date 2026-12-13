# Y2K PC Revival

This project documents the restoration of an approximately 2006 custom-built desktop in an Antec case. The goal is to preserve its original Y2K appearance while making it reliable, affordable and useful again.

The PC has been cleaned, the front-panel issue was fixed, and the system successfully booted into Windows. It is now fully reassembled. The next step is to check whether it starts reliably and test the condition of the original hardware.

## Current Hardware

| Component | Details |
| --- | --- |
| Case | Antec desktop case, exact model unknown |
| Power Supply | Corsair VX450W, 450 watts |
| Motherboard | MSI red PCB with CoreCell branding and an `N1996` marking, exact model unknown |
| Storage | Two Seagate Barracuda 7200.9 120 GB drives |
| Optical Drive | LG Blu-ray/DVD drive, exact model unknown |
| Cooling | Antec 12 V rear case fan |
| Expansion Cards | One blue card and three green cards awaiting identification |

A quality-control marking inside the case reads `CC 2006-4-06 OK`, suggesting the case or system was inspected in 2006.

## Restoration Progress

1. Cleaned dust from the case and internal components and inspected the visible hardware.
2. Attempted the first startup. The system did not boot successfully.
3. Fixed the front-panel issue and reached the BIOS.
4. Encountered a “No Input” message on a later startup attempt.
5. Got a video signal and successfully booted into Windows on the latest attempt.
6. Fully reassembled the PC.

## Current Milestone

**Windows boot confirmed. Reliability testing is next.**

- Test three cold boots and three Windows restarts to see whether the display and operating system load consistently.
- Record the Windows version, CPU model, installed RAM and drives detected by the system.
- Check the health of both hard drives, memory stability and idle temperatures.
- Test the optical drive, USB ports, audio, networking and case fans.
- Record the results in [Benchmarks](benchmarks/README.md).

## Project Plan

- Finish identifying the motherboard, expansion cards and other remaining components.
- Test the original hardware and record a performance baseline.
- Use the test results to decide whether any parts need to be replaced or upgraded.
- Choose a practical use for the restored PC and evaluate Home Assistant as one option.
- Add a custom programming or embedded feature once the system is stable.
- Compare the original condition with the finished restoration.

## Possible Custom Features

- Hardware monitoring dashboard
- Automated benchmark scripts
- Custom backup utility
- ESP32 or Raspberry Pi Pico front-panel display

## Repository Structure

```text
Y2K-PC-Revival/
├── README.md
├── docs/
│   ├── original-hardware.md
│   ├── restoration-plan.md
│   └── upgrade-log.md
├── images/
│   ├── before/
│   ├── during/
│   └── after/
└── benchmarks/
    └── README.md