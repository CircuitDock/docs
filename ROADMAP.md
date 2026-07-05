# CircuitDock Development Roadmap

## Purpose

This roadmap defines the major milestones for the CircuitDock platform.

Rather than assigning arbitrary dates, development is organized around functional milestones. Each milestone builds upon the previous one and should be considered complete before moving to the next.

---

# Current Status

**Current Phase:** Architecture & Foundation

Progress:

- ✅ Branding
- ✅ GitHub Organization
- ✅ Repository Structure
- ✅ Development Environment
- ✅ Initial Application Shell
- 🚧 Architecture Documentation

---

# Milestone 1 – Foundation

## Goal

Establish the project infrastructure.

### Deliverables

- GitHub organization
- Repository structure
- Visual Studio solution
- Avalonia application
- Branding
- Documentation
- Development standards

### Status

✅ Complete

---

# Milestone 2 – Architecture

## Goal

Define the platform before implementing features.

### Deliverables

- Vision
- Architecture
- Roadmap
- Communication protocol
- UI guidelines
- Hardware guidelines

### Status

🚧 In Progress

---

# Milestone 3 – Device Discovery

## Goal

Detect CircuitDock-compatible hardware.

### Features

- USB device detection
- Serial port discovery
- Automatic reconnect
- Device identification
- Device capability reporting

### Success Criteria

When a supported device is connected, CircuitDock Studio automatically detects it and displays it in the Device Manager.

---

# Milestone 4 – Communication

## Goal

Implement the first working communication protocol.

### Features

- HELLO command
- Device identity
- Firmware version
- Hardware version
- Capability discovery
- Error responses

### Success Criteria

Studio successfully exchanges messages with firmware.

---

# Milestone 5 – GPIO

## Goal

Control digital I/O.

### Features

- GPIO read
- GPIO write
- Pin direction
- Pin labels
- Live status

### Success Criteria

User can toggle the onboard LED and control external GPIO.

---

# Milestone 6 – Analog

## Goal

Support analog measurements.

### Features

- ADC reading
- Live graph
- Voltage conversion
- Sample logging

### Success Criteria

Studio displays live analog data.

---

# Milestone 7 – Serial Terminal

## Goal

Integrated serial communication.

### Features

- Terminal
- Hex mode
- Logging
- Timestamping
- Save to file

### Success Criteria

CircuitDock Studio replaces external serial terminal software.

---

# Milestone 8 – Peripheral Tools

## Goal

Support common embedded interfaces.

### Modules

- I²C Explorer
- SPI Inspector
- PWM Generator
- UART Monitor
- CAN Monitor

---

# Milestone 9 – Firmware Management

## Goal

Manage firmware from Studio.

### Features

- Firmware information
- Firmware update
- Bootloader mode
- Progress display
- Verification

---

# Milestone 10 – CircuitDock Hardware

## Goal

Develop dedicated CircuitDock hardware.

### Hardware

- RP2350-based controller
- USB-C
- Protected GPIO
- CAN
- RS-485
- OLED
- Expansion connector
- 3D-printed enclosure

---

# Milestone 11 – SDK

## Goal

Reusable embedded libraries.

### Supported Platforms

- RP2040
- RP2350
- STM32
- ESP32
- Arduino

### Libraries

- GPIO
- ADC
- UART
- SPI
- I²C
- CAN
- USB

---

# Milestone 12 – Advanced Features

Future capabilities.

Examples:

- Plugin system
- Python scripting
- Test automation
- Data plotting
- Logic analyzer support
- Oscilloscope integration
- Cloud synchronization (optional)
- AI assistant
- Workspace profiles

---

# Demo Milestones

These demonstrations serve as major project checkpoints. Each demo should be polished enough to show publicly and demonstrate meaningful progress toward the CircuitDock vision.

## 🎯 Demo 1 – CircuitDock Studio Launch

**Goal**

Launch CircuitDock Studio with the branded user interface.

**Demonstrates**

- Application startup
- Navigation
- Dashboard
- Project branding
- User interface

---

## 🎯 Demo 2 – Device Discovery

**Goal**

Automatically detect a Raspberry Pi Pico connected over USB.

**Demonstrates**

- USB device detection
- Device Manager
- Automatic reconnect
- Device information

---

## 🎯 Demo 3 – First Communication

**Goal**

Exchange messages between CircuitDock Studio and firmware.

**Demonstrates**

- HELLO command
- Device identity
- Firmware version
- Communication protocol

---

## 🎯 Demo 4 – GPIO Control

**Goal**

Toggle the onboard LED from CircuitDock Studio.

**Demonstrates**

- Command execution
- GPIO control
- Real-time status updates

---

## 🎯 Demo 5 – Analog Monitoring

**Goal**

Display live ADC values in the dashboard.

**Demonstrates**

- Data acquisition
- Live updates
- Basic visualization

---

## 🎯 Demo 6 – Engineering Toolkit

**Goal**

Show multiple integrated tools working together.

**Demonstrates**

- Serial Terminal
- GPIO Explorer
- I²C Explorer
- SPI Inspector
- Device Manager

---

## 🎯 Demo 7 – CircuitDock Prototype Hardware

**Goal**

Operate the first custom CircuitDock hardware.

**Demonstrates**

- Custom PCB
- Enclosure
- CircuitDock firmware
- CircuitDock Studio integration

---

## 🎯 Demo 8 – Version 1.0

**Goal**

Present the first public release of the complete CircuitDock platform.

**Demonstrates**

- Complete desktop application
- Embedded firmware
- Hardware platform
- Documentation
- End-to-end workflow

---

# Release Plan

## Version 0.1

Project foundation.

## Version 0.2

Device detection.

## Version 0.3

Communication protocol.

## Version 0.4

GPIO and ADC.

## Version 0.5

Engineering tools.

## Version 0.6

Firmware management.

## Version 0.7

Reference hardware.

## Version 1.0

First public release.

---

# Long-Term Vision

CircuitDock should become the central desktop application for embedded engineering.

Users should be able to:

- Connect hardware
- Discover devices
- Configure peripherals
- Flash firmware
- Monitor communication
- Log data
- Debug embedded systems
- Develop prototypes
- Validate hardware

without leaving the application.

---

# Definition of Done

A milestone is complete when:

- Functionality works reliably.
- Code follows project architecture.
- Unit tests pass.
- Documentation is updated.
- Example project exists (if applicable).
- The feature is ready for demonstration.

---

# Guiding Principle

Every milestone should leave CircuitDock in a releasable state.

Progress should always move toward a polished engineering platform—not just a collection of experimental features.