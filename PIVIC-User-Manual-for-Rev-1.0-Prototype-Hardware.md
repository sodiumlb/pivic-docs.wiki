# Before you proceed
> This user manual only applies to Rev 1.0 prototype hardware. This hardware is only used by firmware developers and a very limited number of testers. 

> The Rev 1.0 prototype hardware has erratas and limitations that require particular care by the user to avoid damage to equipment.

> Read and understand this User Manual before attempting to install PIVIC

> The manual describes using PIVIC with VIC-20 computers only. 

## PIVIC Device Overview
PIVIC is a device replacement for the MOS 6560 and 6561 VIC-I custom ICs used by Commodore in the VIC-20 family of 8-bit computers. It aims to be a low production cost, drop-in replacement with some modern conveniences. PIVIC is part of the OCULA/PIVIC twins project that also targets the Tangerine Oric family of computers and with the OCULA replacement device for the Oric custom ULA.

### Feature Details
* NTSC 6560 emulation mode
* PAL 6561 emulation mode
* CVBS composite analogue video ouput
* Simultanious DVI digital video output (640x480 @ 75Hz)
* Mono analogue audio output

### Compatibility

### Rev 1.0 Erratas
* CVBS resistor ladder DAC mapping to GPIO is reversed. Work around in firmware
* Audio output circuit is not compatible VIC-20 audio circiut. Bodge workaround exists.

### Hardware Limitiations
* Paddle support is missing
* Lightpen support is missing
* Only the VIC-20 used clock output is driven
* CVBS output is directly synthesized on the Luma pin. Chroma is not connected.


### Firmware Limitiations
* DVI output is limited to 640x480 at ca 75Hz.
* DVI colour space is limted RGB332

## PIVIC Firmware Update
> In-device firmware upgrade has not been implemented yet. Normal "Pico style" upgrade is used untill that eventually has been implemented.

PIVIC Firmware is provided as a .UF2 file. No special tools or software are needed to update the PIVIC Firmware - connect PIVIC to a computer via USB, and drag the .UF2 file to the PIVIC USB storage device that appears:
1. Remove PIVIC from the VIC-20
2. Connect the USB-C cable to the computer first
3. Hold down the PIVIC BOOTSEL button (there is only one button)
4. Connect PIVIC to the USB-C cable
5. Release the PIVIC Firmware button
6. PIVIC shows as a USB storage device on the computer. Mount it with your operating system if necessary.
7. On the computer, copy the .UF2 file to the mounted storage device
Wait until the drive becomes disconnected from the computer, or 10 seconds
8. Disconnect the cable, re-install PIVIC in the VIC-20

> **Note** User Files cannot be installed through the virtual USB storage device, it is only for Firmware update. 

Project released firmwares can be downloaded from [https://github.com/sodiumlb/ocula-pivic-firmware/releases](https://github.com/sodiumlb/ocula-pivic-firmware/releases)
> Firmware project may not be public yet

## Configuration
> In-device configuration has not been implemented yet. 

Configuration changes are made by accessing the PIVIC internal monitor program through USB from a host computer.

### Accessing the monitor program


## Installation

### Power
The Rev 1.0 hardware can be powered from both the VCC pin and over USB from a host. This is needed for operation when installed in a computer and for updating firmware when PIVIC is out of circuit. 
Powering over USB when installed is not recommended and could be dangerous.
Rev 1.0 hardware has a diode to make sure power does not flow from VCC to USB, but it will flow from USB to VCC. This basically powers over USB the computer the PIVIC is installed in, which is not good as the VIC-20 can draw a lot of 5V power - over 800mA without periferal devices.  
Even if the host PC can provide the current, the PIVIC diode will become very hot and the increased voltage drop results in unreliable operation of the VIC-20.

### VIC-I Socket

### DVI
> Rev 1.0 hardware has a design weakness where wrong installation of the FFC cable will short 5V to ground. Take care when connecting the FFC cable to both PIVIC and the DVI adapter board.
The FFC cable MUST be installed with the silver cable pads facing DOWN in the sockets at both ends of the cable. 

### USB

### DVI VIC-20 Case Adapter

## Quirk Support
The MOS 6560/6561 have interesting corner cases that need special handling to emulate. Here are particular quirks that have been replicated or rejected.

