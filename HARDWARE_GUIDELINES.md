# CircuitDock Hardware Design Guidelines

## Purpose

This document defines the hardware design standards for all CircuitDock products.

The goal is to ensure every board in the CircuitDock ecosystem follows consistent electrical, mechanical, and manufacturing practices.

---

# Design Philosophy

CircuitDock hardware should be:

- Reliable
- Modular
- Expandable
- Easy to manufacture
- Easy to assemble
- Easy to repair
- Well documented

Hardware should prioritize usability over unnecessary complexity.

---

# Supported Platforms

The initial hardware targets are:

- Raspberry Pi Pico
- Raspberry Pi Pico 2

Future support:

- RP2350
- STM32
- ESP32
- Custom CircuitDock hardware

---

# Design Goals

Every CircuitDock board should:

- Be USB powered
- Be clearly labeled
- Include mounting holes
- Include revision information
- Include test points where practical
- Include ESD protection on external interfaces
- Support field firmware updates

---

# PCB Design Standards

## CAD Software

All PCB designs shall be created using:

- KiCad

Project files should be committed to version control.

---

## Layer Count

Preferred:

- 2-layer for simple boards
- 4-layer for production boards

---

## Units

Use millimeters (mm).

Avoid mixing metric and imperial measurements.

---

## Grid

Preferred placement grid:

- 0.5 mm

Routing grid:

- 0.25 mm

---

# Silkscreen

Every board should include:

- CircuitDock logo
- Board name
- Revision number
- Copyright
- Pin labels
- Connector names
- Polarity markings

Avoid placing silkscreen beneath components.

---

# Component Placement

Group components by function.

Examples:

- Power section
- USB interface
- MCU
- Communication interfaces
- Analog circuitry
- Connectors

Maintain logical signal flow across the PCB.

---

# Power Design

Preferred input:

- USB-C

Operating voltage:

- 5 V input
- 3.3 V logic

Recommendations:

- Reverse polarity protection (where applicable)
- Overcurrent protection
- Input filtering
- Decoupling capacitors close to every IC

---

# USB

Preferred connector:

USB-C

Requirements:

- ESD protection
- Proper CC resistors
- Mechanical reinforcement
- Clearly labeled orientation

---

# GPIO

GPIO should be:

- Clearly labeled
- Grouped logically
- Protected where practical

Preferred connector:

2.54 mm headers

---

# Analog Inputs

Analog signals should be:

- Routed away from noisy digital traces
- Protected with series resistance where appropriate
- Clearly labeled

---

# Communication Interfaces

Preferred support:

- UART
- I²C
- SPI
- CAN
- RS-485

Where practical, connectors should use consistent pinouts.

---

# Indicators

Recommended LEDs:

- Power
- USB activity
- Status
- Error

LED colors should remain consistent across products.

---

# Mechanical Design

Every board should include:

- Mounting holes
- Board dimensions
- Component keep-out areas

Mechanical drawings should accompany production releases.

---

# Enclosures

Primary enclosure method:

3D printed

Preferred materials:

- ASA
- PETG

Design considerations:

- Ventilation
- Cable access
- Fastener access
- Serviceability

---

# Fasteners

Preferred hardware:

- M3 socket head screws
- Brass heat-set inserts for printed parts

Avoid self-tapping screws in printed plastic where possible.

---

# Connectors

Preferred connectors:

- USB-C
- JST-PH
- 2.54 mm headers
- Screw terminals (where appropriate)

Use locking connectors for critical interfaces.

---

# Documentation

Every hardware project should include:

- Schematic
- PCB layout
- BOM
- Assembly drawing
- Manufacturing files
- 3D model
- Assembly instructions
- Revision history

---

# Versioning

Board revisions should follow:

Major.Minor

Examples:

- Rev 1.0
- Rev 1.1
- Rev 2.0

Major revisions indicate hardware changes.

Minor revisions indicate fixes or manufacturing improvements.

---

# Manufacturing

Release packages should contain:

- Gerbers
- Drill files
- Pick-and-place files
- BOM
- PDF schematic
- Assembly drawing
- STEP model

---

# Testing

Every board should support basic validation.

Recommended tests:

- Power verification
- USB enumeration
- GPIO validation
- ADC verification
- Communication interface tests

---

# Future Product Family

Potential products:

- CircuitDock Base
- CircuitDock Mini
- CircuitDock CAN Module
- CircuitDock Sensor Module
- CircuitDock Relay Module
- CircuitDock Power Module
- CircuitDock Test Fixture

All products should follow these guidelines.

---

# Open Hardware

Where practical, CircuitDock hardware should be open-source.

Release:

- Schematics
- PCB files
- BOM
- Assembly documentation

This encourages community improvements and educational use.

---

# Design Principles

Every hardware design should be:

- Reliable
- Repairable
- Reusable
- Modular
- Well documented
- Manufacturable

---

# Guiding Principle

Hardware should feel like it belongs to a family.

Every CircuitDock board should be immediately recognizable through its layout, labeling, connector placement, and design quality.