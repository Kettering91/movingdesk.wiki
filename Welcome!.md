Welcome to the movingdesk wiki!

The guide shows you how to build the MovingDesk project.

This project was successfully launched thanks to the projects of https://github.com/devbis/st7789_mpy and https://github.com/russhughes/gc9a01_mpy

Made by M.G.

# Introduction

With the help of the movingdesk, you are reminded to switch between the sitting and standing postures. Experts agree that sitting and standing for too long is bad for your health. A mixture of 50 percent sitting and standing would then be a good balance. To avoid having to check this myself, I have developed the moving desk. This shows the current sitting or standing time and gives a warning at 45 minutes. This warning is a red light in the display.

# Hardware and Software

An ultrasonic sensor detects a change in the distance from the floor to the tabletop to which the movingdesk is attached. This table top must be adjustable in height. If the table top changes by at least 200 millimeters, a movement is detected and the time is reset. A Pi Pico is programmed with Mircopython. A good tool to run the software is Thonny. First you have to load the appropriate "operating system" on the Pico. This operating system must contain the required libraries. Once the PI Pico is configured, the software can be uploaded.

# BOM

1 x 1.28inch LCD Module with connector

1 x Ultrasonic Sensor - HC-SR04

1 x Raspberry Pi Pico, RP2040 Mikrocontroller-Board with pinheader

1 x Breadboard Jumper Wire Pack

1 x 3d printed object

1 x M4 screw

1 x M4 Insert (optional)

# Wiring

| PIN PICO      | Name           | Device  |
| ------------- |:-------------:| -----:|
| 3V3    | VCC | 1.28inch LCD |
| GND    | GND | 1.28inch LCD |
| GP15   | DIN | 1.28inch LCD |
| GP14   | CLK | 1.28inch LCD |
| GP13   | CS  | 1.28inch LCD |
| GP12   | DC  | 1.28inch LCD |
| GP11   | RST | 1.28inch LCD |
| GP10   | BL  | 1.28inch LCD |
| GND    | GND | HC-SR04 |
| GP20   | Echo  | HC-SR04 |
| GP21   | Trig | HC-SR04 |
| 3V3    | Vcc  | HC-SR04 |

# Pictures

![movingdesk_pic1](https://github.com/Kettering91/movingdesk/blob/main/pictures/pic_1.jpg)

![movingdesk_pic2](https://github.com/Kettering91/movingdesk/blob/main/pictures/pic_2.jpg)

![movingdesk_pic3](https://github.com/Kettering91/movingdesk/blob/main/pictures/pic_3.jpg)
