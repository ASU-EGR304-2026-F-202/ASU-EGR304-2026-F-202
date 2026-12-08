---
title: Team Reflection
---

## Lessons Learned

Throughout the development of our environmental
monitoring system, our team gained experience in
electrical design, PCB manufacturing, component
selection, programming, troubleshooting, and
subsystem integration.

The following are the ten most significant lessons
learned throughout the project.

1. **Component availability is important.**
   Component availability and cost can significantly
   influence design decisions. Identifying available
   components early reduces the likelihood of major
   design changes later in development.

2. **Backup components should be available.**
   The failure of our humidity sensor required a
   last-minute transition to day/night detection.
   Having replacement components available would
   reduce the impact of unexpected hardware failures.

3. **Subsystem communication must be standardized.**
   Establishing consistent pin assignments, voltage
   levels, UART settings, and message structures
   simplifies communication between independently
   developed PCBs.

4. **Individual testing should precede integration.**
   Verifying each subsystem independently makes it
   easier to isolate hardware and software problems
   before connecting the complete system.

5. **PCB footprint accuracy is critical.**
   Component dimensions, pin spacing, and mounting
   requirements must be verified before manufacturing.
   Incorrect footprints can significantly increase
   assembly difficulty.

6. **Component selection affects assembly difficulty.**
   Small components and difficult soldering connections
   can increase assembly time. Selecting components
   with appropriate packages improves manufacturability
   and repairability.

7. **Test points improve troubleshooting.**
   Accessible power, ground, analog signal, and
   communication connections make electrical problems
   easier to identify and resolve.

8. **Design verification should occur early.**
   Reviewing schematics, performing design rule checks,
   and completing manufacturing verification before
   ordering PCBs helps reduce preventable errors.

9. **Project scope must remain realistic.**
   Our original concepts included weather-resistant
   enclosures, battery power, and mounting features.
   Prioritizing the electronic functionality allowed
   the team to focus on the primary sensing and
   communication functions.

10. **Team communication is essential.**
    Independent subsystem development requires regular
    communication between team members. Discussing
    design changes, interface requirements, and
    technical difficulties helps maintain compatibility
    across the complete system.

## Recommendations for Future Students

1. Learn the fundamentals of KiCad, including schematic
   design, custom footprints, PCB layout, and design
   rule checks before beginning the project.

2. Order components early and purchase replacement
   components for critical sensors and other hardware
   that could fail during assembly or testing.

3. Practice microcontroller programming, ADC operation,
   UART communication, and basic digital input/output
   before attempting to integrate multiple subsystems.

4. Establish standardized communication interfaces,
   pin assignments, voltage levels, and message formats
   with teammates early in the design process.

5. Begin PCB assembly and subsystem testing as early
   as possible to allow sufficient time for
   troubleshooting, repairs, and unexpected design
   modifications.
