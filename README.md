# Smart Shower Feedback System

A connected hardware system designed to help users understand and reduce their water consumption through real-time feedback and personalized weekly consumption goals.

## Overview

Water consumption during showers is difficult to visualize, making it challenging for users to understand their usage habits.

This project addresses that problem through two wirelessly connected devices: a sensing device that measures water consumption directly from the showerhead and a display device that translates these measurements into actionable feedback.

## Key Features
- Real-time water flow and consumption monitoring
- Wireless communication between two ESP32 microcontrollers
- Physical gauge, OLED display, and LED feedback
- Customizable weekly water consumption goals
- Progress tracking through an interactive hardware interface

![image](https://github.com/marjyang/techin514-final/blob/main/images/General%20sketch.png)

## Hardware Components
### Sensing Device
![image](https://github.com/marjyang/techin514-final/blob/main/images/sensing_device.JPG)
The sensing device uses a YF-S201 water flow sensor connected to a XIAO ESP32 microcontroller.

The sensor generates electrical pulses proportional to water flow. The ESP32 processes these signals to calculate flow rate and total water consumption before transmitting the data wirelessly to the display device.

### Display Device
![image](https://github.com/marjyang/techin514-final/blob/main/images/display_device.JPG)
The display device uses a second ESP32 microcontroller to receive and process consumption data, providing users with feedback through:

- OLED display: Shows water consumption data and weekly progress.
- Physical gauge: Visualizes progress toward a water consumption goal.
- LED indicators: Provide visual feedback on consumption.
- Interactive buttons: Allow users to adjust their weekly consumption goals and gauge settings.

## System Architecture
### Diagram 1
![image](https://github.com/marjyang/techin514-final/blob/main/images/diagram1.JPG)

### Diagram 2
![image](https://github.com/marjyang/techin514-final/blob/main/images/diagram2.JPG)

The system operates through four stages:
- Data collection: The YF-S201 flow sensor captures water flow measurements and sends pulse signals to the sensing device's ESP32 via GPIO.
- Data processing: The ESP32 converts sensor readings into water consumption and flow rate metrics.
- Wireless transmission: Processed data is transmitted to the display device's ESP32 through HTTP requests.
- User feedback: The display device processes incoming data and updates the OLED display, gauge, and LED indicators. Physical buttons allow users to adjust their consumption goals.

## Technologies
- ESP32 microcontrollers
- YF-S201 water flow sensor
- SSD1306 OLED display
- GPIO and serial communication
- Wireless HTTP communication
- Embedded systems programming
- Physical interface prototyping

## Project Context
Developed as part of the M.S. in Technology Innovation — Connected Devices track at the University of Washington, exploring how sensing technologies, embedded systems, and physical interfaces can encourage more sustainable everyday behaviors.
Independently designed, built, and programmed the complete hardware-software system.
