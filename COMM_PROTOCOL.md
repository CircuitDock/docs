# CircuitDock Communication Protocol

## Purpose

The CircuitDock Protocol defines the communication standard between CircuitDock Studio and compatible embedded devices.

The protocol is designed to be:

- Simple
- Extensible
- Human-readable during development
- Efficient enough for embedded systems
- Transport independent

The first implementation will use USB CDC (virtual serial).

Future transports may include:

- USB HID
- TCP/IP
- BLE
- UART
- CAN

---

# Protocol Philosophy

The protocol should never depend on the physical transport.

CircuitDock Studio communicates with a protocol layer.

The protocol layer communicates over an available transport.

```
CircuitDock Studio
        │
        ▼
CircuitDock Protocol
        │
        ▼
USB CDC / TCP / BLE / CAN
        │
        ▼
Firmware
```

---

# Initial MVP

For the MVP:

Transport:

- USB CDC Serial

Encoding:

- UTF-8 text

Packet Terminator:

```
\n
```

This makes debugging possible using any serial terminal.

---

# Future Binary Protocol

Future versions may support a binary packet format for higher performance.

This document describes Version 1 of the protocol using text commands.

---

# Command Format

Every command consists of:

```
COMMAND ARG1 ARG2 ARG3
```

Example:

```
GPIO_WRITE GP25 HIGH
```

---

# Response Format

Successful responses begin with:

```
OK
```

Example:

```
OK GPIO_WRITE
```

Errors begin with:

```
ERROR
```

Example:

```
ERROR INVALID_PIN
```

---

# Connection Sequence

When Studio detects a device:

```
HELLO
```

Device responds:

```
OK
DEVICE CircuitDock
MODEL Pico2
FW 0.1.0
PROTO 1
CAP GPIO ADC PWM UART
END
```

---

# Required Commands

## HELLO

Purpose:

Establish communication.

Request

```
HELLO
```

Response

```
OK
DEVICE CircuitDock
MODEL Pico2
FW 0.1.0
PROTO 1
END
```

---

## PING

Request

```
PING
```

Response

```
PONG
```

Used for keepalive.

---

## VERSION

Request

```
VERSION
```

Response

```
FW 0.1.0
PROTO 1
```

---

## DEVICE_INFO

Returns hardware information.

Example

```
DEVICE_INFO
```

Response

```
NAME CircuitDock
MODEL Pico2
SERIAL 12345678
```

---

# GPIO Commands

## GPIO_READ

```
GPIO_READ GP15
```

Response

```
VALUE HIGH
```

---

## GPIO_WRITE

```
GPIO_WRITE GP25 HIGH
```

Response

```
OK
```

---

## GPIO_MODE

```
GPIO_MODE GP25 OUTPUT
```

Response

```
OK
```

---

# ADC Commands

Read one ADC channel.

Request

```
ADC_READ ADC0
```

Response

```
VALUE 2.514
```

Voltage is reported in volts.

---

# PWM Commands

Example

```
PWM_SET GP15 1000 50
```

Meaning

```
Frequency = 1000 Hz
Duty = 50%
```

---

# Logging

Devices may send asynchronous log messages.

Example

```
LOG INFO Boot Complete
```

Studio should display these in the log window.

---

# Error Responses

Example

```
ERROR UNKNOWN_COMMAND
```

Possible errors

- UNKNOWN_COMMAND
- INVALID_PIN
- INVALID_ARGUMENT
- PERMISSION_DENIED
- BUSY
- NOT_SUPPORTED
- INTERNAL_ERROR

---

# Device Capabilities

Devices advertise supported features.

Example

```
CAP GPIO
CAP ADC
CAP PWM
CAP UART
```

Studio enables only supported tools.

---

# Timeouts

Recommended defaults

Handshake

- 1000 ms

Normal commands

- 500 ms

Firmware update

- configurable

---

# Version Compatibility

Studio sends:

```
PROTO 1
```

Firmware responds:

```
PROTO 1
```

If versions differ:

```
ERROR PROTOCOL_MISMATCH
```

---

# Security

Version 1 contains no authentication.

Future versions may support:

- Device authentication
- Secure firmware update
- Encrypted transport

---

# Packet Logging

Every packet should be logged.

Example

```
>> HELLO

<< OK

<< DEVICE CircuitDock

<< MODEL Pico2

<< FW 0.1.0
```

---

# Design Goals

The protocol should be:

- Easy to read
- Easy to debug
- Easy to implement
- Easy to extend
- Hardware independent
- Backward compatible

---

# Future Commands

Possible additions

- I2C_SCAN
- I2C_READ
- I2C_WRITE
- SPI_TRANSFER
- CAN_SEND
- CAN_RECEIVE
- UART_SEND
- UART_READ
- FW_UPDATE
- RESET
- REBOOT
- BOOTLOADER

---

# Guiding Principle

The communication protocol should remain stable even as new hardware and transports are introduced.

A device written today should continue working with future versions of CircuitDock Studio whenever practical.