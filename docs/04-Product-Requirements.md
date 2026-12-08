---
title: Product Requirements
---

## Project Objective

This project aims to design and develop a compact environmental
monitoring device capable of measuring and displaying atmospheric
pressure, ambient light levels, and day/night conditions in real time.

The system integrates multiple environmental sensors,
microcontrollers, power regulation circuitry, and a central
display across four interconnected PCBs to provide users
with clear and easily accessible environmental information.

The device targets an atmospheric pressure measurement range
of approximately 300–1100 hPa and an ambient light measurement
range of at least 0–10,000 lux. The day/night detection
subsystem determines whether ambient conditions correspond
to daytime or nighttime.

Measurements are intended to be updated and displayed at
least once every two seconds. The product prioritizes
reliable sensor operation, measurement accuracy, readability,
compact size, affordability, and ease of use for beginner
hobbyists.

The primary goal is to successfully integrate the individual
subsystems into a functional PCB-based prototype.

The original project requirements included relative humidity
measurement. However, following the failure of the humidity
sensor during the final stages of development, the team
replaced this functionality with day/night detection.

The final prototype prioritizes functional environmental
sensing, communication, and subsystem integration. Several
physical enclosure and portability requirements remain
objectives for future development.

## Stakeholders

* **Target group:** Beginner hobbyists who have an interest in gardening, meteorology, environmental monitoring, or electronics.
* **Target purchaser:** Gardening and meteorology enthusiasts or beginner hobbyists who want an affordable and easy-to-use way to monitor local environmental conditions.
* **Customer service:** Responsible for providing users with instructions for setup, operation, troubleshooting, and interpretation of sensor measurements through an instruction manual and instructional video.
* **Marketing & Sales division:** Responsible for advertising the product to gardening and weather enthusiasts through locations such as botanical gardens, nurseries, garden centers, and online hobbyist communities.
* **Retailers:** Require a product that can be safely transported and stored under reasonable variations in temperature, humidity, atmospheric pressure, and vibration.
  
## Use Cases

### User Story #1: Janelle

Janelle is a 42-year-old mother who lives in a mountainous
valley outside of Seattle. The surrounding terrain creates
several microclimates, causing light and atmospheric pressure
to vary throughout the area. As a gardening enthusiast,
Janelle wants to better understand the environmental conditions
affecting her personal garden. She uses the environmental
monitoring device to measure ambient light and atmospheric
pressure and identify day/night conditions around her plants.
By viewing these measurements on the device's display,
Janelle can observe changes in her garden's local environment
and better understand the conditions in which her plants
are growing.

### User Story #2: Marcus

Marcus lives in the Valley of the Sun, where extreme heat,
intense sunlight, and seasonal monsoon storms create rapidly
changing weather conditions. As a meteorology enthusiast,
Marcus enjoys observing these changes and wants a convenient
way to collect environmental measurements around his home.
He uses the environmental monitoring device to measure
atmospheric pressure, ambient light, and day/night conditions.
By viewing these measurements on the device's display,
Marcus can observe how local environmental conditions change
throughout the day and compare his observations with local
weather reports.
## Aspects

1. **Product Design**
    * 1.1 The product shall contain sensors capable of measuring atmospheric pressure, ambient light, and detecting day/night conditions. (P9)
    * 1.2 The product will be in a completely contained unit to prevent water damage. (P8)
    * 1.3 The product will have accessible and replaceable batteries. (P7)
    * 1.4 The product shall connect to teammates' subsystems via an 8-wire ribbon cable using a 2x4 IDC header, following the team's shared pinout (5 digital I/O, 2 analog I/O, 1 ground). (P9)
    * 1.5 The product shall regulate incoming 9V power to a stable 5V supply for the microcontroller and sensors. (P10)

2. **Functionality**
    * 2.1 The product shall distinguish between daytime and nighttime based on ambient lighting conditions. (P10)
    * 2.2 The product shall measure an atmospheric pressure range of approximately 300–1100 hPa with a target accuracy of ±5% of the measured pressure. (P10)
    * 2.3 The product shall measure an ambient light measurement range of at least 0–10,000 lux. (P9)
    * 2.4 Measurements will be updated and displayed at least once every two seconds. (P8)
    * 2.5 The microcontroller shall be capable of receiving and correctly interpreting messages sent by teammates' subsystems through the designated communication pins. (P8)
    * 2.6 The microcontroller shall be capable of transmitting correctly formatted messages to teammates' subsystems through the designated communication pins. (P8)
3. **Interactivity & User Experience**
    * 3.1 	The product shall display current atmospheric pressure, ambient light readings, and day/night status simultaneously on a single screen, legible in direct sunlight. (P8)
    * 3.2 The product shall use a display format that is understandable to a non-technical enthusiast. (P6)

4. **Customization**
    * 4.1 The product shall be offered with a mounting option suitable for outdoor garden placement. (P4)
    * 4.2 The product shall allow the user to select between metric and imperial display units. (P3)
    * 4.3 The enclosure shall be offered in at least one weather-resistant finish suited to prolonged outdoor exposure. (P2)

5. **Manufacturing**
   * 5.1 The PCBs shall be manufacturable and assemblable using standard through-hole and surface-mount components and assembly processes available to the team. (P9)
    * 5.2 All components shall be sourced from suppliers with verified availability at the time of order to avoid production delays. (P7)
    * 5.3 The enclosure shall be manufacturable within the course's budget. (P6)

6. **Safety**
    * 6.1 The product shall limit input current draw to no more than 1.5A to prevent damage to the regulator and connected subsystems. (P10)
    * 6.2 The product's power regulation circuitry shall prevent voltages above 5.5V from reaching the microcontroller or sensors under normal operating conditions. (P10)
    * 6.3 The product shall not expose users to sharp edges, pinch points, or exposed conductive traces during normal handling. (P7)

## Requirement Criteria Specifications

1. **Product Design**
    * 1.1 Confirm via datasheet review that the selected sensors support the required atmospheric pressure and ambient light measurement ranges and day/night detection functionality.
    * 1.2 Apply light water spray to the assembled enclosure for 60 seconds; visually inspect internals for moisture entrance.
    * 1.3 Remove and replace batteries using only fingers.
    * 1.4 Compare connector pin assignment against the team block diagram pinout table.
    * 1.5 Measure regulator output voltage under no-load and full-load conditions with a multimeter; confirm output stays within range.

2. **Functionality**
    * 2.1 Expose the day/night sensor to bright and dark environments and confirm that the system correctly identifies both conditions.
    * 2.2 Compare device pressure readings against a trusted absolute atmospheric pressure measuring device and confirm that the measurement error remains within ±5%.
    * 2.3 Expose the light sensor to calibrated light sources from 0–10,000 lux and confirm readings track within the defined acceptable tolerance.
    * 2.4 Use a timer to confirm the display refresh interval does not exceed 2 seconds across 10 consecutive cycles.
    * 2.5 Receive test messages from teammates' subsystems through the designated communication pins and confirm correct interpretation.
    * 2.6 Transmit formatted test messages through the designated communication pins and confirm successful reception and interpretation by the receiving subsystem.
      
3. **Interactivity & User Experience**
    * 3.1 View display outdoors in direct sunlight and confirm a test user can read all three values.
    * 3.2 Have an untrained test user view the display and correctly state each reading without instruction.

4. **Customization**
    * 4.1 Confirm mounting hardware is included and physically compatible with the enclosure.
    * 4.2 Toggle the unit setting and confirm applicable numerical measurements convert correctly while day/night status remains unchanged.
    * 4.3 Apply water spray to coated enclosure and inspect for finish degradation.

5. **Manufacturing**
   * 5.1 Verify successful PCB manufacturing, component
installation, soldering, and functional testing of
the assembled subsystems.
    * 5.2 Cross-check BOM part numbers against supplier stock at time of order.
    * 5.3 Total projected enclosure material cost against the defined budget limit.

7. **Safety**
   * 6.1 Verify normal operating current using a multimeter and review the power budget, fuse ratings, and regulator specifications to confirm appropriate overcurrent protection.
    * 6.2 Vary input voltage at the barrel jack, measure voltage at sensor supply pins, and confirm it never exceeds 5.5V.
    * 6.3 Physically handle the assembled unit and enclosure and check for exposed traces or pinch points.
## Final Product Requirements Assessment

The following table evaluates the final prototype against
the product requirements established during development.

| Requirement | Description | Final Status |
|---|---|---|
| 1.1 | Environmental sensing capabilities | Implemented with revised sensor selection |
| 1.2 | Water-resistant enclosure | Not Met |
| 1.3 | Replaceable batteries | Not Met |
| 1.4 | Ribbon cable communication | Implemented; connector configuration differs from original specification |
| 1.5 | 9V to 5V power regulation | Implemented |
| 2.1 | Day/night detection | Implemented |
| 2.2 | Atmospheric pressure measurement | Implemented; accuracy requires further verification |
| 2.3 | Ambient light measurement | Implemented; full measurement range requires verification |
| 2.4 | Two-second measurement updates | Requires verification |
| 2.5 | Receive subsystem messages | Implemented through centralized display subsystem |
| 2.6 | Transmit subsystem messages | Implemented |
| 3.1 | Simultaneous display of measurements | Implemented; sunlight readability not verified |
| 3.2 | Understandable display format | Implemented; formal user testing not performed |
| 4.1 | Outdoor mounting option | Not Met |
| 4.2 | Metric and imperial unit selection | Requires verification |
| 4.3 | Weather-resistant enclosure finish | Not Met |
| 5.1 | PCB manufacturing and assembly | Met |
| 5.2 | Component availability | Met for components obtained |
| 5.3 | Enclosure manufacturing within budget | Not Met; enclosure not constructed |
| 6.1 | Maximum input current of 1.5A | Supported by power budgets; requires measurement verification |
| 6.2 | Supply voltage below 5.5V | Regulated power implemented; full verification required |
| 6.3 | Protection from exposed conductive traces | Not Met; enclosure not constructed |

## Final Design Evaluation

The final prototype demonstrated the primary functionality
of a modular environmental monitoring system, including
environmental sensing, microcontroller processing,
regulated power delivery, UART communication, and
centralized display functionality.

The original humidity measurement requirement was not
satisfied due to sensor failure. However, day/night
detection was implemented as an alternative sensing
function.

Several requirements related to weather resistance,
portability, mounting, and physical protection were
not implemented in the final prototype.

These remaining requirements provide a foundation for
the improvements proposed in Team Version 2.0.

## Open Questions

* Can we move towards a recyclable and repairable product, for example, with ZIF connectors and glue-free assembly?
* Can we improve on failing or self-igniting batteries?
* How long should the device run on a set of batteries? Is there a target battery life?
