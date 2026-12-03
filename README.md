# X40 Haptic Vest · 40-point VR feedback system

I built this 40-point haptic vest during my electronics engineering internship at **BAMIGOS VR LLP**. I distributed 40 vibration motors across the front and back of the jacket and designed four motor-controller PCBs and an ESP32 main-controller PCB to coordinate them over I²C. I use my modified Senseshift X40 firmware with the bHaptics app for pattern playback and motor tests.

![Front view of the assembled X40 vest](images/haptic-jacket-front-view.jpg)

## Features and system layout

| Subsystem | Design | Quantity |
| --- | --- | --- |
| Haptic points | DC vibration motors in three-part printed housings | 40 |
| Motor controllers | PCA9685 PWM drivers with transistor and diode motor stages | 4 boards, 10 motors each |
| Main controller | ESP32 DevKit V1 carrier with four Type-C interconnects | 1 board |
| Power | Two 21700 cells in 1S2P, BMS, charging module and DPDT switch | 1 battery subsystem |
| Firmware and interface | Senseshift X40 configuration, Bluetooth and bHaptics patterns | 1 ESP32 |

I assigned one motor-controller PCB to each quadrant: front left (FL), front right (FR), back left (BL) and back right (BR). The four Type-C sockets on my main PCB are wired in parallel for the bus. I set each board's identity with its address-selection solder pads.

## Hardware files

| Item | Source and drawings | What it contains |
| --- | --- | --- |
| ESP32 main controller | [Gerber archive](hardware/main-controller/source.zip) · [schematic and PCB](hardware/main-controller/schematic-pcb.pdf) · [active BOM](hardware/main-controller/active-bom.pdf) | 59.5 × 51 mm PCB, ESP32 module carrier, four Type-C sockets, battery and charging connections |
| Motor controller | [Gerber archive](hardware/motor-controller/source.zip) · [active BOM](hardware/motor-controller/active-bom.xlsx) | 35.75 × 31.50 mm PCB with PCA9685 and ten transistor/diode channels |
| Full parts list | [Component list](hardware/component-list.xlsx) | Project-level shopping and assembly parts |

![Main controller layout](images/main-controller-layout.png)
![Motor controller layout](images/motor-controller-layout.png)

I use the Type-C cables as internal interconnects for board power and I²C. Check their pin mapping against my schematics and use cables wired for this build.

### Motor-controller addresses

I soldered the designated address-selection pads on each motor PCB. My scanner sketch reports these addresses:

| Quadrant | Address | Motors |
| --- | --- | --- |
| Front left (FL) | `0x41` | M0–M9 |
| Front right (FR) | `0x42` | M0–M9 |
| Back left (BL) | `0x44` | M0–M9 |
| Back right (BR) | `0x48` | M0–M9 |

I also see the PCA9685 all-call address `0x70` in some scans. I use the four individual addresses to confirm that all quadrant boards are connected.

## Bring-up and test

1. I inspect battery polarity, solder joints, Type-C wiring and the selected address pads. My build uses two 4500 mAh 21700 cells in **1S2P**, a 1S BMS and a charging module.
2. I connect the four motor controllers to the main board and check the motor connector polarity before connecting the actuators.
3. I upload [I2C_Scanner_TestCode.ino](code/I2C_Scanner_TestCode.ino) with Arduino IDE. At **115200 baud**, I look for `0x41`, `0x42`, `0x44` and `0x48`. The scanner repeats every five seconds.
4. I open [my modified Senseshift 0.7.0 archive](code/Senseshift_Firmware_0.7.0_X40.zip) in PlatformIO, select **`bhaptics_tactsuit_x40`**, then build, upload and inspect the serial monitor. I use this archive because the original upstream version gave me Bluetooth connection problems on this build.
5. I connect with the bHaptics app and test each motor separately. I use a known pattern such as Heartbeat to check orientation. The front layout appears horizontally inverted in the app, so I verify each motor's physical position.

### My firmware changes

I modified the Senseshift X40 configuration to improve Bluetooth behavior in my prototype. I also added battery voltage smoothing. In `firmware/mode_configs/bhaptics/tactsuit_x40.cpp`, the battery reading on GPIO35 passes through voltage scaling, a divider conversion and `MovingAverageFilter(5)`. The filter averages a rolling window of five readings before the firmware maps voltage to battery level. This reduces fluctuations in the battery value shown by the app. The source comment mentions 20 samples, but the configured filter size in this archive is **five**.

The linked ZIP contains the modified PlatformIO source, its X40 configuration and the original **GPL-3.0** license. I removed generated `.pio` build output and IDE caches from this repository copy. The firmware retains its own GPL-3.0 terms; my repository's MIT license applies to the original hardware files and scanner sketch.

## Motor housings and assembly

I designed the [motor housing models](cad/motor) with an outer bottom, internal body and outer top. The [controller enclosure models](cad/controller) contain a base and lid. For my build I used 40 motor housings, 160 M3 × 8 mm screws for the motors, and four controller enclosures with 12 more M3 × 8 mm screws.

1. I soldered a two-pin connector to each motor and insulated the joints with narrow heat sleeve.
2. I covered the motor and wire joint with wider heat sleeve, then fitted the motor into the bottom housing while keeping adhesive clear of its moving shaft.
3. I glued the internal body into place without leaving the motor loose and ran a motor test.
4. I fixed the top housing through the fabric with four screws, installed each controller in its printed enclosure and attached it to the jacket.
5. I routed each quadrant's M0–M9 wires to its matching PCB, insulated the joints and secured the wires with zip ties.

![40 assembled motors](images/40-assembled-motors.jpg)
![Motor controller boards](images/motor-controller-pcbs.jpg)

## Prototype gallery

| Vest front | Vest back |
| --- | --- |
| ![Front of the vest](images/haptic-jacket-front-view.jpg) | ![Back of the vest](images/haptic-jacket-back-view.jpg) |

| Main PCB | Motor PCB inside enclosure |
| --- | --- |
| ![Main ESP32 PCB](images/main-esp32-controller-top-view.jpg) | ![Motor PCB in enclosure](images/motor-controller-pcb-inside-enclosure.jpg) |

I included more assembly photos in [images](images), showing connector soldering, heat sleeving, motor mounting and the controller enclosure from multiple angles.

## Troubleshooting notes

- When a quadrant address is missing, I check its address pads, cable continuity, Type-C joints, power and PCA9685 soldering. Seeing only `0x70` does not identify the missing board.
- When a motor activates in the wrong position, I check the quadrant wiring and M0–M9 labels, then confirm the app's front-orientation reversal with a known pattern.
- I test motors one at a time during bring-up. Activating many motors together has caused voltage drops and ESP32 Bluetooth disconnections on my prototype.
- I developed the included firmware variant after encountering Bluetooth identification and disconnection issues with the original version. If connection problems recur, I inspect its BLE configuration and capture the serial output during startup.

## Author and license

**Spandan Choudhury** · Electronics engineering internship at BAMIGOS VR LLP · [@BeamCruzer](https://github.com/BeamCruzer)

I publish my original hardware files and I²C scanner under [MIT](LICENSE). The included Senseshift firmware has a separate GPL-3.0 license inside its ZIP.
