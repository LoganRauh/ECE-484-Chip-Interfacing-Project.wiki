# ECE 484 Project 1 - Chip Interfacing WIKI

## Intro
For this project I had to select a chip and interface with it depending on what online resources I was able to find for the component. 
I was able to find general datasheets for various USB chips so I interfaced by utilizing the USB chip in a low voltage Arduino circuit.

## USB Chip
I initially purchased and presented on the USB chip cp2102 2.0, this ended up being a difficult product to use as the drivers available 
weren't compatible with my device, so it couldn't transmit data from my laptop to the microcontroller. I later purchased and successfully used a USB chip SHU09C. This product had a specific link to the compatible drivers on the package.

## USB Chip software
The software for the chip itself was rather simple. Installing the previously mentioned drivers was required in order for my device to recognize the chip, I did this by typing manage devices and updating drivers for the detected USB device. After that it functioned like a typical USB cable that you would get in an Arduino kit.

## Hardware
After installing the chip I originally used it with a LED Arduino circuit but later tried it with an LCD circuit, this ended up being the
same circuit as our LCD peripheral lab. The circuit itself is the same excluding the USB chip. Below is two schematics, first is the
supplied circuit schematic for the LCD circuit. Second is a drawn schematic for the USB including the pins for the Arduino that you need
to connect the USB to.

Note about USB pin assignment, the TXD pin designed to transmit data and the RXD pin designed to receive data connect to opposite pins on the
Arduino board. So in my case TXD goes to RX and RXD goes to TX. This due to inconsistences in what these letters and abbreviations mean on 
boards or chips.

LCD Schematic:
https://imgur.com/a/6diF6jA

USB Schematic:
https://imgur.com/a/XFMHBfG

## Demo
The circuit shown is designed to print a message onto the LCD screen, there is also a potentiometer to adjust the transparency of the LCD
characters. The USB chip is substituting in for a typical USB cable that comes with Arduino kits. It allows for the code to be uploaded 
onto the microcontroller. This circuit uses C code compatible with Arduino with AVR that we've used in this course thus far.

This is a link for demonstrating the chip and circuit working: 
https://www.youtube.com/shorts/hL3l39_X4xE

