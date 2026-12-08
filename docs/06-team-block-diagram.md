---
title: Team Block Diagram
---

## Introduction

The final team design consists of three independent
sensor PCBs and a centralized LCD display subsystem.

Each sensor subsystem collects and processes environmental
measurements before transmitting digital data to the
LCD display subsystem through UART communication.

The modular design allows each subsystem to operate
independently while contributing to the functionality
of the complete environmental monitoring system.

## Design Considerations

The following questions were considered during the
development of the team block diagram:

- What communication protocol should be used?
- What microcontroller ports should be assigned?
- What are the primary components of each subsystem?
- How should power and ground connections be organized?
- How can independent subsystem testing be simplified?

## Final Team Block Diagram

<img width="1167" height="822" alt="Final Team Block Diagram" src="https://github.com/user-attachments/assets/8374a7d5-2f82-45af-b17f-0fd5016c8a6e" />

**Figure 1:** Final environmental monitoring system
block diagram.

## Design Decisions

UART was selected as the communication protocol because
of its simplicity, compatibility with the selected
microcontrollers, and the team's previous experience
with serial communication.

Three separate ribbon cable connections were selected
to allow each sensor subsystem to communicate independently
with the LCD display subsystem.

This arrangement simplifies troubleshooting by allowing
individual subsystems and communication connections to
be tested independently.

The modular architecture also allows individual
subsystems to be repaired or modified without requiring
significant changes to the remaining subsystems.

## Product Requirements

The team block diagram supports the product requirements
through the following design features:

| Design Feature | Contribution to Product Requirements |
|---|---|
| Independent Sensor Subsystems | Collect individual environmental measurements. |
| Microcontrollers | Process sensor measurements and generate digital data. |
| UART Communication | Transfers numerical measurements to the LCD subsystem. |
| Ribbon Cable Connections | Provides standardized connections between subsystems. |
| Voltage Regulation | Provides appropriate operating voltages for subsystem components. |
| LCD Display | Presents environmental measurements to the user. |
| Modular Architecture | Simplifies assembly, testing, maintenance, and troubleshooting. |

## Communication and Message Structure

The system uses one-way UART communication from each
sensor subsystem to the LCD display subsystem.

Each sensor subsystem processes its measurements locally
before transmitting the resulting numerical data.

The message structure allows the receiving subsystem
to identify the measurement type and extract the
corresponding numerical value.

For example, the pressure-sensing subsystem transmits
messages using the following format:

`PRESS,1013.2`

The identifier indicates that the transmitted value
represents atmospheric pressure, while the numerical
portion represents the measured pressure in hPa.

Using an identifiable message structure simplifies
data processing and allows the LCD subsystem to
distinguish between different environmental measurements.

## Conclusion

The final team design uses UART communication and
three independent ribbon cable connections to integrate
the sensor subsystems with a centralized LCD display.

This architecture supports the environmental monitoring
requirements while improving subsystem independence,
maintainability, and troubleshooting capabilities.

## Resources

The final team block diagram and its editable source
files are available below.

[Download Team Block Diagram Source Files](Team-Block-Diagram.zip)
