# CircuitDock UI Guidelines

## Purpose

This document defines the user interface principles for CircuitDock Studio.

The goal is to create a professional engineering application that is intuitive, consistent, responsive, and scalable.

Every new feature should follow these guidelines.

---

# Design Philosophy

CircuitDock is an engineering tool.

The interface should prioritize:

- Clarity
- Efficiency
- Consistency
- Readability

The application should feel closer to:

- Visual Studio
- VS Code
- KiCad
- STM32CubeIDE

than to a consumer application.

---

# User Experience Goals

Users should be able to:

- Find devices quickly
- Access tools easily
- Understand device status immediately
- Perform engineering tasks with minimal clicks

The interface should never hide important information.

---

# Application Layout

CircuitDock Studio uses four primary regions.

```
+---------------------------------------------------------------+
| Header                                                        |
+------------+--------------------------------------------------+
| Navigation |                                                  |
|            |                                                  |
|            |                Workspace                         |
|            |                                                  |
|            |                                                  |
+------------+--------------------------------------------------+
| Status Bar                                                    |
+---------------------------------------------------------------+
```

---

# Header

The header contains:

- CircuitDock branding
- Current workspace
- Connected device status
- Future quick actions

The header should remain uncluttered.

---

# Navigation Panel

The left navigation contains engineering tools.

Example:

```
Dashboard

Devices

Serial Terminal

GPIO

ADC

PWM

I²C

SPI

CAN

Logs

Settings
```

Navigation items should always remain in the same order.

---

# Workspace

The workspace displays the currently selected tool.

Only one primary tool should be visible at a time.

Future versions may support multiple docked windows.

---

# Status Bar

The status bar should always display:

- Connection status
- Selected device
- Current operation
- Background activity

Example:

```
Ready

Connected

Firmware Updating...

Scanning USB...

Disconnected
```

---

# Color Palette

Primary Blue

```
#0066FF
```

Background

```
#0A0F1A
```

Surface

```
#101826
```

Border

```
#1F2A3A
```

Text

```
#FFFFFF
```

Secondary Text

```
#8C95A5
```

Success

```
#00C853
```

Warning

```
#FFC107
```

Error

```
#FF5252
```

---

# Typography

Primary Font

Segoe UI

Future options:

- Inter
- Aptos

---

# Icons

Icons should use Microsoft's Fluent icon set where practical.

Rules:

- One icon per navigation item.
- Avoid decorative icons.
- Icons should communicate function.

---

# Buttons

Buttons should communicate actions.

Examples:

Connect

Disconnect

Read

Write

Scan

Update Firmware

Buttons should use sentence case.

---

# Cards

Dashboard cards should display:

- One metric
- One label
- Optional icon

Example:

```
Connected Devices

1
```

---

# Dialogs

Dialogs should:

- Explain the problem.
- Offer a solution.
- Never expose internal exceptions.

Bad

```
NullReferenceException
```

Good

```
Unable to connect to the selected device.

Please verify the USB cable and try again.
```

---

# Logging

Logs should include:

Timestamp

Severity

Source

Message

Example

```
12:14:32

INFO

USB

Device Connected
```

---

# Navigation Rules

Navigation should never unexpectedly change pages.

Long-running operations should not interrupt user workflows.

---

# Loading Indicators

Show progress whenever an operation takes longer than approximately 300 milliseconds.

Examples:

- Device scan
- Firmware update
- Hardware detection

---

# Error Handling

Every error should:

- Explain what happened.
- Explain how to recover.

Avoid technical jargon where possible.

---

# Accessibility

Support:

- Keyboard navigation
- High DPI displays
- Dark mode
- Screen readers where practical

---

# Window Behavior

Remember:

- Window size
- Position
- Theme
- Recently connected devices

---

# Future UI Features

Potential additions:

- Dockable panels
- Multiple devices
- Split views
- Floating windows
- Workspace layouts

---

# Design Principles

Every screen should answer three questions immediately:

1. What am I looking at?

2. What is the current device doing?

3. What can I do next?

If the interface answers those questions clearly, it is following the CircuitDock design philosophy.

---

# Guiding Principle

A great engineering interface should disappear into the background and allow engineers to focus on solving hardware problems.