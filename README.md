# 6gend-sns-db-1

9-Axis IMU Sensing Daughter Board for the END Platform
Part of the **AMBIENT-6G Energy Neutral Device (END) Platform**.
https://github.com/AMBIENT-6G/END-Platform

## Overview

The **6gend-sns-db-1** is a sensing daughter board for the END Platform featuring the **ICM-20948** 9-axis inertial measurement unit (IMU). The board provides motion and orientation sensing capabilities through a combination of a 3-axis accelerometer, 3-axis gyroscope, and 3-axis magnetometer integrated into a single device.

Designed for low-power embedded applications, the board enables experimentation with motion tracking, activity recognition, orientation estimation, and context-aware sensing within energy-constrained systems. The ICM-20948 supports both I²C and SPI communication, allowing flexible integration with the END Platform motherboard.

## Features

- **ICM-20948** 9-axis IMU
- 3-axis accelerometer
- 3-axis gyroscope
- 3-axis magnetometer
- Support for both I²C and SPI communication
- Interrupt output for event-driven sensing
- Configurable communication interface through resistor options
- Compatible with END Platform sensing connector
- Low-power operation suitable for battery-powered systems
- On-board decoupling and signal-conditioning circuitry
- Designed for motion sensing and inertial navigation research

## Board Image

![Picture of the PCB design in KiCAD](6gend-sns-db-1.png)

## Hardware Architecture

### ICM-20948 Inertial Measurement Unit

The board is built around the **ICM-20948**, a highly integrated 9-axis motion tracking device.

The device integrates:

| Sensor | Measurement |
|----------|----------|
| Accelerometer | Linear acceleration |
| Gyroscope | Angular velocity |
| Magnetometer | Magnetic field strength |

### Communication Interfaces

The ICM-20948 supports both **I²C** and **SPI** communication interfaces. Through configurable resistor populations, the daughter board can be adapted to the requirements of the host system.

### Interrupt Support

The IMU interrupt output is routed to the platform connector to support event-driven sensing. This allows the microcontroller to remain in low-power modes until relevant motion events occur.

Typical interrupt sources include:

- Motion detection
- Data-ready events
- Activity changes
- Threshold crossings

Using interrupts can significantly reduce overall system power consumption in energy-constrained applications.

## Design Status

**Status: Under Development**

The hardware has been:

- Designed
- Manufactured
- Assembled

Current activities include:

- Sensor validation
- Motion sensing characterization
- Interrupt testing
- Low-power operation verification
- Integration testing with the END Platform

## License

### CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)

This project is released under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal**.

You may:

- Study the design
- Modify the design
- Manufacture the design
- Distribute the design

provided that derivative hardware designs remain available under the same license.

A copy of the license can be obtained from:

https://cern-ohl.web.cern.ch/

## Citation

If you use this design in academic work, please cite:

*6gend-sns-db-1: 9-Axis IMU Sensing Daughter Board for the AMBIENT-6G END Platform*  
DRAMCO Research Group, KU Leuven.

## Contact

**DRAMCO Research Group**  
KU Leuven – Ghent Campus  
Gebroeders De Smetstraat 1  
9000 Ghent  
Belgium

END Platform Repository:  
https://github.com/AMBIENT-6G/END-Platform