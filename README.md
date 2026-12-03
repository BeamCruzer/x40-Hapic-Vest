# X40 Haptic Vest · 40-point VR feedback system

A wearable haptic vest built during my electronics engineering internship at **BAMIGOS VR LLP**. Forty individually controlled vibration motors are distributed across the front and back of the jacket. Four custom motor-controller PCBs and one ESP32 main-controller PCB coordinate the motors over an I²C bus. The prototype uses Senseshift firmware and the bHaptics app for pattern playback and motor checks.

![Front view of the assembled X40 vest](images/haptic-jacket-front-view.jpg)

## Features and system layout

| Subsystem | Design | Quantity |
| --- | --- | --- |
| Haptic points | DC vibration motors in three-part printed housings | 40 |
| Motor controllers | PCA9685 PWM drivers with transistor and diode motor stages | 4 boards, 10 motors each |
| Main controller | ESP32 DevKit V1 carrier with four Type-C interconnects | 1 board |
| Power | Two 21700 cells in 1S2P, BMS, charging module and DPDT switch | 1 battery subsystem |
| Firmware and interface | Senseshift X40 configuration, Bluetooth and bHaptics patterns | 1 ESP32 |

Each motor controller serves one quadrant: front left (FL), front right (FR), back left (BL) or back right (BR). The four Type-C sockets on the main PCB are wired in parallel for the bus, so quadrant identity comes from address-selection solder pads, not socket position.

## Hardware files

| Item | Source and drawings | What it contains |
| --- | --- | --- |
| ESP32 main controller | [Gerber archive](hardware/main-controller/source.zip) · [schematic and PCB](hardware/main-controller/schematic-pcb.pdf) · [active BOM](hardware/main-controller/active-bom.pdf) | 59.5 × 51 mm PCB, ESP32 module carrier, four Type-C sockets, battery and charging connections |
| Motor controller | [Gerber archive](hardware/motor-controller/source.zip) · [schematic and PCB](hardware/motor-controller/schematic-pcb.pdf) · [active BOM](hardware/motor-controller/active-bom.xlsx) | 35.75 × 31.50 mm PCB with PCA9685 and ten transistor/diode channels |
| Full parts list | [Component list](hardware/component-list.xlsx) | Project-level shopping and assembly parts |
| Detailed build guide | [X40 documentation](docs/x40-documentation.pdf) | PCB assembly, motor housing, wiring and firmware installation |

![Main controller layout](images/main-controller-layout.png)
![Motor controller layout](images/motor-controller-layout.png)

The Type-C interconnects carry board power and I²C signals. Verify their actual pin mapping against the schematics and use cables wired for this build. These sockets serve as internal board interconnects.

### Motor-controller addresses

Solder the designated address-selection pads on each motor PCB before installation. The test sketch should report these addresses:

| Quadrant | Address | Motors |
| --- | --- | --- |
| Front left (FL) | `0x41` | M0–M9 |
| Front right (FR) | `0x42` | M0–M9 |
| Back left (BL) | `0x44` | M0–M9 |
| Back right (BR) | `0x48` | M0–M9 |

The PCA9685 all-call address `0x70` may also appear in a scan. It does not establish that all four quadrant boards are connected.

## Bring-up and test

1. Inspect the PCBs and confirm battery polarity, solder joints, Type-C wiring and the intended address pad on each motor PCB. The source documentation specifies two 4500 mAh 21700 cells in **1S2P** with a 1S BMS and a charging module.
2. Connect the four controllers to the main board with the intended Type-C interconnects. Attach the vest motors only after checking their connectors and polarity.
3. Upload [I2C_Scanner_TestCode.ino](code/I2C_Scanner_TestCode.ino) to the ESP32 with Arduino IDE. Open Serial Monitor at **115200 baud** and check for `0x41`, `0x42`, `0x44` and `0x48`. The sketch scans every five seconds.
4. Open the supplied Senseshift **0.7.0** firmware archive in PlatformIO and select its **X40 bHaptics environment** for the ESP32. Build, upload and inspect the serial monitor. The original build documentation specifies that supplied archive because its tested configuration differs from the upstream release.
5. Connect through the bHaptics app and test one motor at a time. Use a known pattern such as Heartbeat to check orientation. The documented front layout appears horizontally inverted in the app, so confirm the physical position for each point.

The firmware archive in the source folder is a separate Senseshift project carrying **GPL-3.0**. It has its own license and build files. This repository contains the custom hardware designs and the small I²C scanner; consult the original project documentation for the exact firmware archive used for this prototype.

## Motor housings and assembly

The [motor housing models](cad/motor) contain the outer bottom, internal body and outer top. The [controller enclosure models](cad/controller) contain a base and lid. The source build guide specifies 40 motor housings, 160 M3 × 8 mm screws for the motors, and four controller enclosures with 12 more M3 × 8 mm screws.

1. Solder each two-pin motor connector and insulate the solder joints with narrow heat sleeve.
2. Cover the motor and wire joint with wider heat sleeve. Fit the motor into the bottom housing, keeping adhesive clear of its moving shaft.
3. Glue the internal body into place without leaving the motor loose, then run a motor test.
4. Fix the top housing through the fabric with four screws. Install each controller in its printed enclosure and attach it to the jacket.
5. Route each quadrant's M0–M9 wires to its matching PCB and insulate the joints. Use zip ties to keep wiring clear of moving parts.

![40 assembled motors](images/40-assembled-motors.jpg)
![Motor controller boards](images/motor-controller-pcbs.jpg)

## Prototype gallery

| Vest front | Vest back |
| --- | --- |
| ![Front of the vest](images/haptic-jacket-front-view.jpg) | ![Back of the vest](images/haptic-jacket-back-view.jpg) |

| Main PCB | Motor PCB inside enclosure |
| --- | --- |
| ![Main ESP32 PCB](images/main-esp32-controller-top-view.jpg) | ![Motor PCB in enclosure](images/motor-controller-pcb-inside-enclosure.jpg) |

Additional assembly references are in [images](images), including connector soldering, heat sleeving, motor mounting, and the controller enclosure from multiple angles.

## Troubleshooting notes

- Missing quadrant address: verify its address solder pads, cable continuity, Type-C joints, power and PCA9685 soldering. A scan showing `0x70` alone does not identify the missing board.
- Incorrect motor position: check quadrant wiring and M0–M9 labels against the front/back layout in the [build guide](docs/x40-documentation.pdf). Confirm the app's front-orientation reversal using a known pattern.
- Bluetooth dropouts under load: test motors individually. The original report records supply voltage drop and ESP32 disconnects when many motors are activated together.
- BLE recognition and reconnection: the prototype also encountered device identification and intermittent connection behavior during start-up. Check the firmware's BLE configuration and capture serial logs when reproducing it.

## Author and license

**Spandan Choudhury** · Electronics engineering internship at BAMIGOS VR LLP · [@BeamCruzer](https://github.com/BeamCruzer)

The repository's original hardware files and I²C test sketch are published under [MIT](LICENSE). The Senseshift firmware has a separate GPL-3.0 license and is not covered by this repository's MIT license.
