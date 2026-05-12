# Before you proceed
> This user manual is up to date for Rev 1.2 hardware and v0.1.4 firmware.

> Read and understand this User Manual before attempting to install PIVIC

> The manual describes using PIVIC with VIC-20 computers only. 

## PIVIC Device Overview
PIVIC is a device replacement for the MOS 6560 and 6561 VIC-I custom ICs used by Commodore in the VIC-20 family of 8-bit computers. It aims to be a low production cost, drop-in replacement with some modern conveniences, in the size and shape of the DIP-40 original. PIVIC is part of the OCULA/PIVIC twins project that also targets the Tangerine Oric family of computers and with the OCULA replacement device for the Oric custom ULA.

![PIVIC PCB with annotation](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_device_overview_annotated_1_1.jpg)

### Feature Details
* NTSC 6560 emulation mode
* PAL 6561 emulation mode
* CVBS composite analogue video ouput
* Simultanious DVI digital video output (multiple DVI display modes)
* Mono analogue audio output
* Experimental digital audio over DVI
* Paddle input support
* Light pen input support

### Compatibility
* VIC-20s with S-Video mods may not look correct when connected to S-Video display inputs when PIVIC CVBS output is in direct synthesis mode. Starting with Rev 1.2 hardware, separate luma and chroma DAC output is also supported but has to be enabled in the configuration. 

### Hardware revisions

#### Rev 1.0
Initial prototype version

##### Rev 1.0 Erratas
* CVBS resistor ladder DAC mapping to GPIO is reversed. _Fixed in Rev 1.1_ 
* Audio output circuit is not compatible VIC-20 audio circiut. _Fixed in Rev 1.1_
* Wrongly inserted FFC cable would short 5V to GND. _Fixed in Rev 1.1_

#### Rev 1.1
Fix for Rev 1.0 erratas, add paddle, light pen and second clock output support. Switch to lower cost 2MB flash device.
Rev 1.1b is an updated PCB layout for production optimisations.

##### Rev 1.1 Erratas
* **DO NOT USE PADDLES WITH Rev 1.1 BOARDS** Paddle input voltage protection diodes missing current limiters - low ohm paddles may cause high currents. _Fixed in Rev 1.2_

#### Rev 1.2
Fix for Rev 1.1 erratas. Removed unused colour RAM data bits GPIO pins, added 2 bit chroma resistor ladder DAC and , changed video buffer to filtered video buffer devices. Firmware starting with v0.1.2 includes detection logic to identify and support both Rev 1.1 and Rev 1.2 hardware. FFC cable connector moved further in on PCB to make it easier to connect cable in-circuit. Simple 1st order RC PWM audio filter added.

##### Rev 1.2 Erratas
* Chroma DAC bits assigned "wrong side" of luma DAC thus could not work according to original plan. Worked around in PIO SW, giving increased luma precisin as a 5+2 DAC instead of the original 3+2 design. "Sync" DAC bit from orignal plan is unused. _Work-around in FW v0.1.2_

### Current Hardware Limitiations
* Colour RAM data bits are not connected. PIVIC keeps a shadow copy internally from the CPU writes.

### Current Firmware Limitiations
* DVI colour space is limted RGB332
* DVI output is not in-synch with CVBS output (tearing and stutter)
* Phi output not used by VIC-20 is not driven

## PIVIC Firmware Update
> In-device firmware upgrade has not been implemented yet. Normal "Pico style" upgrade is used untill that eventually has been implemented.

PIVIC Firmware is provided as a single .UF2 file. No special tools or software are needed to update the PIVIC Firmware - connect PIVIC to a computer via USB, and drag the .UF2 file to the PIVIC USB storage device that appears:
1. Remove PIVIC from the VIC-20
2. Connect the USB-C cable to the computer first
3. Hold down the PIVIC BOOTSEL button (there is only one button)
4. Connect PIVIC to the USB-C cable
5. Release the PIVIC Firmware button
6. PIVIC shows as a USB storage device on the computer. Mount it with your operating system if necessary.
7. On the computer, copy the .UF2 file named "pivic-firmware_version.uf2" to the mounted storage device
Wait until the drive becomes disconnected from the computer, or 10 seconds
8. Disconnect the cable, re-install PIVIC in the VIC-20

> **Note** User Files cannot be installed through the virtual USB storage device, it is only for Firmware update. 

Project released firmwares can be downloaded from [https://github.com/sodiumlb/ocula-pivic-firmware/releases](https://github.com/sodiumlb/ocula-pivic-firmware/releases)
> **Note** Project publish .UF2 files for both PIVIC and OCULA in the same releases. Only the .UF2 file named "pivic-firmware_version.uf2" is for PIVIC.

## Configuration
> In-device configuration has not been implemented yet. 

Configuration changes are made by accessing the PIVIC internal monitor program through USB from a host computer. 

### Accessing the monitor program over USB
During normal operation the USB port on PIVIC acts as a USB CDC serial device that can be interacted with using an appropriate terminal program.

> ***Note*** Before connecting to USB, read the [section regarding power](https://github.com/sodiumlb/pivic-docs/wiki/PIVIC-User-Manual#power)
Due to the power challenge on Rev 1.0 hardware, it is recommended to power on the VIC-20 before connecting USB, and disconnecting USB before powering off the VIC-20.
1. Connect PIVIC to a modern host computer with a USB-C cable _without_ pressing the BOOTSEL button.
2. Identify the USB device that has been connected (OS specific)
3. Open your terminal program of choice. E.g. from commandline
* Linux: minicom -D /dev/ttyACM0
* MacOS: screen /dev/cu.usbmodem1
* WebSerial: [WebSerial Terminal program](https://googlechromelabs.github.io/serial-terminal/) (Requires browser with WebSerial support, like Chrome or Edge)

### Monitor Commands
The PIVIC monitor program has the following working commands.
```
HELP (command)      - This help or expanded help for command or rom.
HELP ABOUT|SYSTEM   - About includes credits. System for general usage.
STATUS              - Show hardware status.
SET (attr) (value)  - Change or show settings.
REBOOT              - Cold start. Load and start selected boot ROM.
LOAD (name)         - Load CVBS palette
SAVE (name)         - Save CVBS palette and make default for current mode
COLOUR|COLOR (n)    - Select CVBS colour from current palette for tuning
TUNE (+|-)(h|s|b)   - Tune selected colour hue, saturation, brightness
0000 (00 00 ...)    - Read or write memory.
MODELINE ()()()..   - Test alternative DVI modes.
TEST                - Test input pins on device
````
The SET command allows peristent configuration of PIVIC.
```
SET SPLASH (0|1)    - Disable or enable splash screen.
SET SPLASH enables or disables splash screen shown before the computer
clears the screen memory at boot
 0 - disable splash screen
 1 - enable spash screen (Default)

SET DVI (n)         - Query or set display type for DVI output.
SET DVI selects the display mode for DVI output.
  See command output for available modes (VIC emulation mode dependent)

SET AUDIO (0|1)     - Disable or enable digital audio over DVI 
 0 - disable digital audio (Default)
 1 - enable digital audio

SET BIAS (n)        - Adjust the DC bias on the analogue audio. (Default 80)
  
SET MODE (0|1|2|3)  - Query or set VIC mode (PIVIC only)
SET MODE selects the type of VIC emulation(PIVIC only)
  0 - VIC 6560 NTSC/60 CVBS on Luma
  1 - VIC 6561 PAL/50 CVBS on Luma (Default)
  2 - VIC 6560 NTSC/60 S-VIDEO
  3 - VIC 6561 PAL/50 S-VIDEO
  (test modes omitted)
```

## Installation

PIVIC installs as a replacement of the 6560 or 6561 VIC chip in a computer system like the VIC-20. If the original chip is soldered, it will need be desoldered to be replaced. It is recommeded adding a socket to the motherboard to avoid future soldering work to change VIC chips.
> Testers: We don't recommend desoldering working VIC chips for the purpose of testing PIVIC. 

Note the orientation of the original VIC chip and the end with an indendtation/notch. PIVIC must be oriented such that the USB-C connector is on the same end as the original chip indent. This picture is an example mounting in a PAL VIC-20 CR.

![PIVIC mounted in VIC-20 CR](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_mounted_in_system.jpg)

If the RF shield around the video circuit is in place, it is recommeded to leave the shield lid off to allow the FFC cable to route over the edge of the can and avoid the chance of shorting against the pins of PIVIC when multiple sockets are used.

### Power
The Rev 1.1 hardware can be powered with +5V from both the VCC pin (from the motherboard) and over USB from a host. This is needed for operation when installed in a computer and for updating firmware when PIVIC is out of circuit. 
Two diodes ensures power can only flow into PIVIC, thus it is not possible to power the VIC-20 over USB, nor power USB from the VIC-20. 
> ***Experts only*** Do not attept this if uncertain. Solder bridge pads SW1 and SW2 on the underside of PIVIC bypass the protection diodes. Connecting both bridges creates direct connection between VIC-20 and USB power.

### VIC-I Socket
It is highly highly recommended to mount PIVIC in a socket and not to solder it to the computer motherboard. Test devices have been using turned pins to replicate the legs of of the original DIP-40 IC package. All options are compromises and care should be taken when choosing how to mate PIVIC with the VIC-20.

Turned pins are thicker than normal IC legs and will bend the leaves on single and dual leaf sockets. They may no longer work properly or at all with normal legged ICs. It may work fine with PIVIC, but directly mounting PIVIC in single or dual leaf sockets is not recommended because of the trouble it may cause later.

For low-cost IC-like flat pins, using parts of long pinned "stacking" headers has shown success and is the new recommended approach for replacement into existing leaf based sockets and low profile applications.

If PIVIC has turned pins it is recommeded to use an extra (single or dual) leaf socket as adapter between PIVIC and the motherboard socket. This basically gives PIVIC thinner legs that are easier to insert/remove and are much more gentle on the motherboard socket.
> The additional socket will also increase the chances of bad connections and the thinner legs are more prone to bending.

***Do not use excessive force when mounting PIVIC in any socket! If all pins are not in the socket gaps, the socket pins may be permanently damaged*** If PIVIC doesn't mount easily, stop and use a pin header or similar width tool to open the socket recepticals for PIVIC to better fit. 

### DVI
The FFC cable MUST be installed with the silver cable pads facing DOWN in the sockets at both ends of the cable.

![FFC connecting to PIVIC with cable the wrong way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_connect_bad.jpg)![FFC connecting to PIVIC with cable the right way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_connect_good.jpg)

![FFC connecting to PIVIC with cable the wrong way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_ffc_connect_bad.jpg)![FFC connecting to PIVIC with cable the right way](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_ffc_connect_good.jpg)

The FFC connector is of latch type. Before connecting the cable, flip the black plastic latch carefully to the open position before inserting the cable and closing the latch
> Inserting nails or tools too far into the FFC socket to flip the latch open may bend or break contacts inside the connector. Ask me how I know...

![FFC latch connector](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/pivic_ffc_latch.jpg)

### USB

### DVI VIC-20 Case Adapter
The prototype 3D printed plastic case adapter can mount the DVI connector in either the cassette or user port of the a VIC-20 family computer.

1. Remove the transport protection plate from the adapter.
![DVI transport plate remove](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_adapter11_transport_remove.jpg)
2. Disassmeble the DVI connector PCB and the adapter latch from the plastic adapter.
3. From the outside of the VIC-20 case, slide the plastic adapter's slit onto the edge connector in the chosen port.
4. Adjust position to your liking
![DVI mount in case](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_adapter11_mount_1.jpg)
5. Connect the FFC cable to the DVI adapter PCB now. It will not be easy later.
6. From the inside of the VIC-20 case, insert the DVI adapter PCB into the plastic adapter, metal connector first.
![DVI mount in case](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_adapter11_mount_2.jpg)
7. Push the DVI adapter outwards in the plastic adapter till adapter tabs fill the PCB holes.
8. Fix the DVI PCB to the plastic adapter with adapter latch. There are two latch positions to choose from.
If the case opening is small enough that the PCB fixes the adapter in the case - choose the position away from the case. This gives the best securing against tilting of the PCB out of the adapter.
![DVI adapter latch away](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_adapter11_mount_3a.jpg)
If the PCB slides under the case opening - choose the position nearest to the case. This fixes the adapter best to the case.
![DVI adapter latch near](https://github.com/sodiumlb/pivic-docs/blob/main/docs/images/dvi_adapter11_mount_3b.jpg)

## Analogue video palette tuning
The palette of the analogue CVBS and S-Video palettes are tunable and configurable per mode busing the COLOUR|COLOR, TUNE, LOAD and SAVE monitor commands. 

COLOUR|COLOR selects a single palette entry for tuning with the TUNE command. Use 0-15 to select each of the 16 colours, or 16 for burst (global chroma).

TUNE adjusts hue (phase), saturation (chroma) and brightness (luma) for the current selected colour with the COLOUR command. Only one parameter can be tuned per command.

 `+h`/`-h` adjust hue 1 step

 `+s`/`-s` adjust saturation 1 step

 `+b`/`-b` adjust brightness 1 step

Note when tuning burst the adjustments have opposite effect on the parameters.
Note that S-Video saturation is limited and coarser, two steps are needed per change.

LOAD a named palette previously stored with SAVE\ and make it the active palette (but not default). Palettes are uniqe per mode
To load the internal default palette: - 

  `LOAD -`

To load a palette from a different mode, prefix with full mode path: /<mode_num>/name. E.g. to load an NTSC CVBS palette named 'muted' when in SVIDEO mode: 

  `LOAD /0/muted`

SAVE a named palette for the current mode and make it the default palette for this mode. Palettes are unique per mode.

### Examples - Adjusting Over-saturated S-Video
Using an S-Video mode may show over-saturated colours. Instead of modifying each colour individually, and because the saturation is expresed as the relative difference between the burst amplitude and the colour amplitude, this can be addressed by increasing the saturation of the burst instead of decreasing each colour's saturation.
```
colour 16
tune +s
tune +s
save muted
```
This selects the burst palette entry, boosts the chroma amplitude by 2, and saves it as the default palette for this mode with the name "muted".
Since the display saturation is using the burst amplitude as reference, this will reduce the overall saturation for the palette.

### Example - Adjusting one colour brightness
This example shows increasing the brightness of colour 1 - white, by two notches.
```
colour 1
tune +b
tune +b
save my_new_palette
```
## Quirk Support
The MOS 6560/6561 have interesting corner cases that need special handling to emulate. Here are particular quirks that have been replicated or rejected.

