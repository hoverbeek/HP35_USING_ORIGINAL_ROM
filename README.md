# HP-35 — Original ROM Emulator

This is a remake of the original HP-35 scientific calculator, using only AI to develop the emulator code, under human technical guidance and verification.

**[Try the HP-35 emulator online](https://hoverbeek.github.io/HP35_USING_ORIGINAL_ROM/)**

<img src="https://upload.wikimedia.org/wikipedia/commons/3/34/HP-35_Red_Dot.jpg" alt="Original Hewlett-Packard HP-35 Red Dot calculator from 1972" width="260">

*Original HP-35 Red Dot. Photograph by [Mister rf](https://commons.wikimedia.org/wiki/File:HP-35_Red_Dot.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Unmodified image.*

## Table of contents

- [About the project](#about-the-project)
- [Features](#features)
- [AI-assisted development](#ai-assisted-development)
- [References](#references)
- [Version history](#version-history)
  - [0.18](#018)
  - [0.19](#019)
  - [0.20](#020)
  - [0.21](#021)

## About the project

Rather than recreating the mathematical functions using modern libraries, this project emulates the original HP-35 processor and executes the original ROM microcode.

For now, this is a standalone HTML project with embedded CSS and JavaScript. Everything runs directly in the browser, without a backend, external dependencies, installation or compilation.

## Features

- Original 1972 firmware and corrected revision 4.
- 768 ten-bit ROM words per firmware revision.
- Emulation of the original CPU registers and digit-oriented arithmetic.
- Automatic continuous execution after boot and firmware selection.
- Integrated debugger, single-step execution and register inspection.
- Instruction-level tracing, including a dedicated trace of LN(2).

## AI-assisted development

The emulator implementation was developed using AI, with human guidance on architecture, requirements, testing and verification. Original firmware and historical instruction references are not AI-generated.

This is an experimental research project. Display multiplex timing is not reproduced exactly, and boot diagnostics remain experimental.

## References

- [Nonpareil by Eric Smith](https://github.com/brouhaha/nonpareil) — reference for Classic instruction encodings and behavior (GPLv2).
- Original HP firmware is embedded in the current prototype. No claim of ownership or redistribution license for that firmware is made here.
- [HP35_esp32](https://github.com/hoverbeek/HP35_esp32) — a separate clean-room reimplementation of the HP-35.

## Version history

### 0.18
- Original and corrected ROM execution, integrated debugger and LN(2) instruction trace.
- Continuous execution must be started manually.

### 0.19
- Continuous execution starts automatically after successful initial ROM boot.
- Version number updated in the page title and heading.
- Changes developed on branch `0.19`; not merged into `main`.
- Debugger is expanded by default on page load; it can still be collapsed manually.

### 0.20
- Automatically restart continuous execution after selecting either ROM revision.
- Preserve the expanded debugger and automatic startup behavior.
- Replace the obsolete Nonpareil website link with Eric Smith's GitHub repository.
- Update the application version to 0.20.
- Add a linked table of contents to the README.

### 0.21
- Show a short explanation of the historical calculation bug when the original 1972 ROM is selected, with the example `2.02 → ln → eˣ`.
- Hide the explanation when the corrected ROM is selected.
- Update the application version to 0.21.
- Position the original ROM bug explanation beside the firmware dropdown, wrapping on narrow screens.
- Add side-by-side comparison displays driven by actual execution of both ROM images on independent CPUs.
- Split the original ROM bug explanation into two lines.
- Recreate the original 35-key HP-35 keyboard layout and black, blue and ivory key colors, retaining all ROM key addresses.
