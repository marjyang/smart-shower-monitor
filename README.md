# Smart Shower: IoT Water Monitoring System

A connected hardware system that monitors real-time water consumption and helps users develop more sustainable shower habits through visual feedback and customizable weekly consumption goals.

![Completed Prototype](images/devices.png)

*Final sensing device (left) and interactive display device (right).*

Developed as part of the M.S. in Technology Innovation, Connected Devices track at the University of Washington.

## Overview

Water consumption during showers is difficult to visualize, making it challenging for users to understand and manage their usage habits.

This project addresses this problem through two wirelessly connected devices: a sensing device that measures water flow directly from the showerhead and a display device that provides real-time consumption feedback and tracks progress toward weekly water usage goals.

![Concept Sketch](images/General%20sketch.png)

## Key Features

- Real-time water flow and consumption monitoring
- Bluetooth Low Energy (BLE) communication between two ESP32 microcontrollers
- Custom PCB design and physical enclosures
- Interactive OLED display, physical gauge, and LED indicators
- Customizable weekly water consumption goals
- Sensor data filtering and power consumption optimization

## Hardware Components

### Sensing Device

![Sensing Device](images/sensing_device.JPG)

The sensing device uses a YF-S201 water flow sensor connected to a XIAO ESP32 microcontroller.

The sensor generates electrical pulses proportional to water flow. The ESP32 processes these signals to calculate flow rate and total water consumption before transmitting the processed data to the display device via BLE.

### Display Device

![Display Device](images/display_device.JPG)

The display device uses a second ESP32 microcontroller to receive and process water consumption data.

It provides users with feedback through:

- **OLED display:** Displays water consumption data and weekly progress.
- **Physical gauge:** Visualizes progress toward the user's water consumption goal.
- **LED indicators:** Provide additional visual feedback on consumption.
- **Interactive buttons:** Allow users to adjust their weekly consumption goals and gauge settings.

## System Architecture

### Final Implementation

```mermaid
flowchart LR
    A[YF-S201 Flow Sensor] -->|GPIO| B[Sensing ESP32]
    B -->|BLE| C[Display ESP32]
    C -->|GPIO| D[LED Indicators]
    C -->|I2C| E[OLED Display]
    C -->|GPIO| F[Gauge Needle]
    G[User Buttons] -->|GPIO| C
```

The system operates through four stages:

1. **Data collection:** The YF-S201 flow sensor captures water flow measurements and sends pulse signals to the sensing device's ESP32.
2. **Data processing:** The ESP32 converts sensor readings into flow rate and water consumption metrics, applying threshold-based filtering to exclude anomalous measurements.
3. **Wireless transmission:** Processed data is transmitted to the display device's ESP32 using Bluetooth Low Energy (BLE).
4. **User feedback:** The display device updates the OLED display, physical gauge, and LED indicators. Users can adjust their consumption goals through physical buttons.

### Early Design Explorations

Initial architecture sketches explored Wi-Fi and HTTP-based communication before transitioning to BLE in the final prototype.

![Initial System Architecture](images/diagram1.JPG)

![Initial Hardware Architecture](images/diagram2.JPG)

## Engineering Considerations

### PCB and Physical Design

Designed custom PCBs and physical enclosures for both the sensing and display devices, considering component placement, device dimensions, and usability.

### Signal Processing

Tested water flow sensor readings and identified anomalous measurements caused by potential signal noise. Implemented threshold-based filtering to reduce the impact of these measurements on consumption data.

### Power Consumption

Analyzed power consumption across different operating modes and evaluated battery capacity, device dimensions, and usability to inform battery selection and power management decisions.

### Future Improvements

- Improve sensor accuracy through additional signal filtering and calibration.
- Improve enclosure sealing and water resistance.
- Further optimize battery efficiency through sleep and idle modes.

## Technologies

| Category | Technologies |
|---|---|
| Microcontrollers | ESP32, XIAO ESP32 |
| Sensors | YF-S201 water flow sensor |
| Communication | Bluetooth Low Energy (BLE) |
| Interfaces | GPIO, I2C |
| User interface | SSD1306 OLED, LEDs, physical gauge, buttons |
| Hardware development | PCB design, physical enclosures, embedded systems prototyping |

## Project Documentation

[View Project Presentation](https://docs.google.com/presentation/d/1SsYDr6QxjxMwfvTTqo00hGL_MDbLSlwGZ2sHtvcOYuo/edit)

The presentation includes detailed system architecture, PCB designs, component photographs, signal processing experiments, battery analysis, budget considerations, and a prototype demonstration.
