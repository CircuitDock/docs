# CircuitDock Architecture

## Purpose

This document defines the high-level architecture for the CircuitDock ecosystem.

CircuitDock is designed as a modular embedded development platform made of desktop software, firmware, hardware, protocol definitions, documentation, and examples.

---

# System Overview

CircuitDock consists of four primary layers:

```
CircuitDock Studio
        │
        ▼
CircuitDock Protocol
        │
        ▼
CircuitDock Firmware
        │
        ▼
CircuitDock Hardware
```

Each layer has a single responsibility and communicates only with adjacent layers.

---

# Major Components

## CircuitDock Studio

The desktop application.

Responsibilities:

- Device discovery
- User interface
- Tool modules
- Logging
- Settings
- Firmware updates
- Data visualization
- Protocol communication

---

## CircuitDock Protocol

Defines the communication contract between Studio and connected devices.

Responsibilities:

- Handshake
- Command format
- Response format
- Error handling
- Version negotiation
- Capability discovery
- Future firmware update support

---

## CircuitDock Firmware

Firmware running on supported microcontrollers.

Responsibilities:

- USB communication
- Command handling
- GPIO control
- ADC reading
- PWM output
- Peripheral access
- Device metadata
- Health reporting

---

## CircuitDock Hardware

Physical hardware supported by CircuitDock.

Responsibilities:

- USB interface
- GPIO breakout
- Protected I/O
- Communication transceivers
- Expansion connectors
- Mechanical design

---

# Desktop Application Architecture

The desktop application should eventually consist of several projects.

```
CircuitDock.sln
│
├── CircuitDock.Studio
├── CircuitDock.Core
├── CircuitDock.Devices
├── CircuitDock.Protocol
├── CircuitDock.Common
└── CircuitDock.Tests
```

---

## CircuitDock.Studio

Avalonia UI.

Contains:

- Views
- ViewModels
- Themes
- Icons
- Navigation
- Application startup

The UI should never communicate directly with hardware.

---

## CircuitDock.Core

Contains application services.

Examples:

- Logging
- Settings
- Workspace
- Navigation
- Tool coordination

---

## CircuitDock.Devices

Responsible for hardware discovery.

Examples:

- USB detection
- Serial port discovery
- Connection management
- Device registry
- Auto reconnect

---

## CircuitDock.Protocol

Implements the CircuitDock communication protocol.

Responsibilities:

- Packet creation
- Packet parsing
- Command serialization
- Response decoding
- CRC
- Version negotiation

---

## CircuitDock.Common

Shared types.

Contains:

- Constants
- Enums
- Utility functions
- Models
- Result types

---

## CircuitDock.Tests

Automated testing.

Includes:

- Protocol tests
- ViewModel tests
- Mock devices
- Communication tests

---

# MVP Architecture

The first MVP intentionally remains simple.

```
CircuitDock Studio
        │
        ▼
Device Service
        │
        ▼
USB CDC Serial
        │
        ▼
Raspberry Pi Pico
```

No networking.

No plugins.

No cloud.

Just a robust desktop application communicating over USB.

---

# Communication Flow

```
User launches CircuitDock Studio
        │
        ▼
Scan USB serial devices
        │
        ▼
Send HELLO packet
        │
        ▼
Receive identity packet
        │
        ▼
Display connected device
        │
        ▼
User executes command
        │
        ▼
Firmware executes request
        │
        ▼
Firmware returns response
        │
        ▼
Update UI
```

---

# Device Capability Model

Every CircuitDock-compatible device reports its capabilities.

Possible capabilities:

- GPIO
- ADC
- PWM
- UART
- I²C
- SPI
- CAN
- Firmware Update
- Logging
- Bootloader

The desktop application enables only supported tools.

---

# Tool Module Architecture

Every engineering tool follows the same pattern.

```
Tool
│
├── View
├── ViewModel
├── Service
└── Protocol Commands
```

Examples:

- Dashboard
- Device Manager
- Serial Terminal
- GPIO Explorer
- ADC Monitor
- PWM Generator
- I²C Explorer
- SPI Inspector
- CAN Monitor
- Logs
- Settings

---

# Firmware Architecture

The firmware should remain modular.

```
main.c
usb.c
protocol.c
commands.c
gpio.c
adc.c
pwm.c
device_info.c
logging.c
```

Avoid placing all functionality inside `main.c`.

---

# Firmware Responsibilities

The firmware must:

- Initialize hardware
- Start USB CDC
- Receive packets
- Validate commands
- Execute operations
- Return structured responses
- Report firmware version
- Report hardware version
- Report capabilities

---

# Hardware Architecture

Initial target hardware:

- Raspberry Pi Pico
- Raspberry Pi Pico 2

Future CircuitDock hardware:

- RP2350
- USB-C
- Protected GPIO
- ADC inputs
- CAN
- RS-485
- OLED display
- Rotary encoder
- Expansion connector
- 3D printed enclosure

---

# Repository Architecture

```
CircuitDock
│
├── .github
├── branding
├── desktop
├── firmware
├── hardware
├── docs
├── examples
├── sdk
└── website
```

Each repository should have a single responsibility.

---

# Dependency Rules

Dependencies always point inward.

```
Studio
   │
   ▼
Core
   │
   ▼
Devices
   │
   ▼
Protocol
   │
   ▼
Common
```

Never create circular dependencies.

---

# Design Principles

## Separation of Concerns

UI code should never directly manipulate hardware.

---

## Testability

Device logic should be testable without requiring hardware.

---

## Extensibility

Adding a new tool should not require modifying existing tools.

---

## Capability Awareness

Only display functionality supported by the connected device.

---

## Logging First

Every important operation should be logged.

---

## Graceful Failure

Disconnecting hardware should never crash the application.

---

# MVP Success Criteria

The architecture is validated when CircuitDock Studio can:

1. Launch successfully.
2. Discover a Raspberry Pi Pico.
3. Perform a protocol handshake.
4. Display device information.
5. Toggle the onboard LED.
6. Read one ADC channel.
7. Display timestamped logs.
8. Recover from disconnects gracefully.

---

# Future Architecture

Future versions may include:

- Plugin framework
- Python scripting
- Test automation
- Multiple connected devices
- Data plotting
- Firmware updates
- Project management
- Cloud synchronization (optional)
- AI assistant
- Marketplace for plugins

---

# Architecture Rule

**CircuitDock should always be designed as a platform—not a collection of individual tools.**

Every new feature should integrate cleanly into the overall ecosystem and strengthen the platform rather than exist as a standalone utility.