# Before you proceed
> This user manual only applies to Rev 1.0 prototype hardware. This hardware is only used by firmware developers and a very limited number of testers. 

> The Rev 1.0 prototype hardware has erratas and limitations that require particular care by the user to avoid damage to equipment.

> Read and understand this User Manual before attempting to install PIVIC

> The manual describes using PIVIC with VIC-20 computers only. 

## PIVIC Device Overview
PIVIC is a device replacement for the MOS 6560 and 6561 VIC-I custom ICs used by Commodore in the VIC-20 family of 8-bit computers. It aims to be a low production cost, drop-in replacement with some modern conveniences. PIVIC is part of the OCULA/PIVIC twins project that also targets the Tangerine Oric family of computers and with the OCULA replacement device for the Oric custom ULA.

![PIVIC PCB with annotation](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_device_overview_annotated.jpg)

### Feature Details
* NTSC 6560 emulation mode
* PAL 6561 emulation mode
* CVBS composite analogue video ouput
* Simultanious DVI digital video output (640x480 @ 75Hz)
* Mono analogue audio output

### Compatibility

### Rev 1.0 Erratas
* CVBS resistor ladder DAC mapping to GPIO is reversed. _Work around in firmware._
* Audio output circuit is not compatible VIC-20 audio circiut. _Bodge workaround exists._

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

![FFC connecting to PIVIC with cable the wrong way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_connect_bad.jpg)![FFC connecting to PIVIC with cable the right way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_connect_good.jpg)

![FFC connecting to PIVIC with cable the wrong way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_ffc_connect_bad.jpg)![FFC connecting to PIVIC with cable the right way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_ffc_connect_good.jpg)

The FFC connector is of latch type. Before connecting the cable, flip the black plastic latch carefully to the open position before inserting the cable and closing the latch
> Inserting nails or tools too far into the FFC socket to flip the latch open may bend or break contacts inside the connector. Ask me how I know...

![FFC latch connector](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_latch.jpg)

### USB

### DVI VIC-20 Case Adapter
The prototype 3D printed plastic case adapter can mount the DVI connector in either the cassette or user port of the a VIC-20 family computer.
> Current prototype has insufficient edge to securely mount in all cases. Take care when disconnecting the external cable.

1. Disassmeble the DVI connector PCB from the plastic adapter
2. From the outside of the VIC-20 case, slide the plastic adapter's slit onto the edge connector in the chosen port.
3. Adjust position to your liking
4. Connect the FFC cable to the DVI adapter PCB now. It will not be easy later.
5. From the inside of the VIC-20 case, insert the DVI adapter PCB into the plastic adapter, metal connector first
6. Push the DVI adapter outwards in the plastic adapter till the screw holes line up
![DVI case adapter assembly](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_adapter_assemble.jpg)

7. Fix the DVI PCB to the plastic adapter with appropriate screws.
> Warning! Using too long screws may damage the VIC-20 edge connector!

## Quirk Support
The MOS 6560/6561 have interesting corner cases that need special handling to emulate. Here are particular quirks that have been replicated or rejected.

