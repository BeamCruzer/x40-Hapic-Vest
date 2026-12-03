# X40 Haptic Vest · 40-point VR feedback system

This 40-point haptic vest was developed during an electronics engineering internship at **BAMIGOS VR LLP**. It distributes 40 vibration motors across the front and back of the jacket. Four custom motor-controller PCBs and an ESP32 main-controller PCB coordinate the motors over I²C. The modified Senseshift X40 firmware supports pattern playback and motor testing through the bHaptics app.

![Front view of the assembled X40 vest](images/haptic-jacket-front-view.jpg)

## Features and system layout

| Subsystem | Design | Quantity |
| --- | --- | --- |
| Haptic points | DC vibration motors in three-part printed housings | 40 |
| Motor controllers | PCA9685 PWM drivers with transistor and diode motor stages | 4 boards, 10 motors each |
| Main controller | ESP32 DevKit V1 carrier with four Type-C interconnects | 1 board |
| Power | Two 21700 cells in 1S2P, BMS, charging module and DPDT switch | 1 battery subsystem |
| Firmware and interface | Senseshift X40 configuration, Bluetooth and bHaptics patterns | 1 ESP32 |

One motor-controller PCB serves each quadrant: front left (FL), front right (FR), back left (BL) and back right (BR). The main PCB's four Type-C sockets are wired in parallel for the bus. Address-selection solder pads identify each controller.

## Hardware files

| Item | Source and drawings | What it contains |
| --- | --- | --- |
| ESP32 main controller | [Gerber archive](hardware/main-controller/source.zip) · [schematic and PCB](hardware/main-controller/schematic-pcb.pdf) · [active BOM](hardware/main-controller/active-bom.pdf) | 59.5 × 51 mm PCB, ESP32 module carrier, four Type-C sockets, battery and charging connections |
| Motor controller | [Gerber archive](hardware/motor-controller/source.zip) · [active BOM](hardware/motor-controller/active-bom.xlsx) | 35.75 × 31.50 mm PCB with PCA9685 and ten transistor/diode channels |
| Full parts list | [Component list](hardware/component-list.xlsx) | Project-level shopping and assembly parts |

![Main controller layout](images/main-controller-layout.png)
![Motor controller layout](images/motor-controller-layout.png)

The Type-C cables carry board power and I²C between the controllers. Check their pin mapping against the schematics and use cables wired for this build.

### Motor-controller addresses

Each motor PCB needs its designated address-selection pads soldered. The scanner sketch should report these addresses:

| Quadrant | Address | Motors |
| --- | --- | --- |
| Front left (FL) | `0x41` | M0–M9 |
| Front right (FR) | `0x42` | M0–M9 |
| Back left (BL) | `0x44` | M0–M9 |
| Back right (BR) | `0x48` | M0–M9 |

The PCA9685 all-call address `0x70` can also appear in a scan. Confirm all four quadrant boards using their individual addresses.

## Bring-up and test

1. Inspect battery polarity, solder joints, Type-C wiring and the selected address pads. The build uses two 4500 mAh 21700 cells in **1S2P**, a 1S BMS and a charging module.
2. Connect the four motor controllers to the main board and check motor connector polarity before attaching the actuators.
3. Upload [I2C_Scanner_TestCode.ino](code/I2C_Scanner_TestCode.ino) with Arduino IDE. At **115200 baud**, check for `0x41`, `0x42`, `0x44` and `0x48`. The scanner repeats every five seconds.
4. Open the [modified Senseshift 0.7.0 archive](code/Senseshift_Firmware_0.7.0_X40.zip) in PlatformIO, select **`bhaptics_tactsuit_x40`**, then build, upload and inspect the serial monitor. This version addresses Bluetooth connection problems encountered with the original upstream version on this build.
5. Connect with the bHaptics app and test each motor separately. Use a known pattern such as Heartbeat to check orientation. The front layout appears horizontally inverted in the app, so verify each motor's physical position.

### Firmware changes

The modified Senseshift X40 configuration improves Bluetooth behavior in this prototype and smooths the battery voltage reading. In `firmware/mode_configs/bhaptics/tactsuit_x40.cpp`, the battery reading on GPIO35 passes through voltage scaling, a divider conversion and `MovingAverageFilter(5)`. The filter averages a rolling window of five readings before the firmware maps voltage to battery level. This reduces fluctuations in the battery value shown by the app. The source comment mentions 20 samples, but the configured filter size in this archive is **five**.

The linked ZIP contains the modified PlatformIO source, its X40 configuration and the original **GPL-3.0** license. Generated `.pio` build output and IDE caches were removed from this repository copy. The firmware retains its GPL-3.0 terms. The repository's MIT license applies to the original hardware files and scanner sketch.

## Motor housings and assembly

The [motor housing models](cad/motor) contain an outer bottom, internal body and outer top. The [controller enclosure models](cad/controller) contain a base and lid. The build uses 40 motor housings, 160 M3 × 8 mm screws for the motors, and four controller enclosures with 12 more M3 × 8 mm screws.

1. Solder a two-pin connector to each motor and insulate the joints with narrow heat sleeve.
2. Cover the motor and wire joint with wider heat sleeve. Fit the motor into the bottom housing, keeping adhesive clear of its moving shaft.
3. Glue the internal body into place without leaving the motor loose, then run a motor test.
4. Fix the top housing through the fabric with four screws. Install each controller in its printed enclosure and attach it to the jacket.
5. Route each quadrant's M0–M9 wires to its matching PCB, insulate the joints and secure the wires with zip ties.

![40 assembled motors](images/40-assembled-motors.jpg)
![Motor controller boards](images/motor-controller-pcbs.jpg)

## Prototype gallery

| Vest front | Vest back |
| --- | --- |
| ![Front of the vest](images/haptic-jacket-front-view.jpg) | ![Back of the vest](images/haptic-jacket-back-view.jpg) |

| Main PCB | Motor PCB inside enclosure |
| --- | --- |
| ![Main ESP32 PCB](images/main-esp32-controller-top-view.jpg) | ![Motor PCB in enclosure](images/motor-controller-pcb-inside-enclosure.jpg) |

More assembly photos are available in [images](images), showing connector soldering, heat sleeving, motor mounting and the controller enclosure from multiple angles.

## Troubleshooting notes

- Missing quadrant address: check its address pads, cable continuity, Type-C joints, power and PCA9685 soldering. Seeing only `0x70` does not identify the missing board.
- Wrong motor position: check the quadrant wiring and M0–M9 labels, then confirm the app's front-orientation reversal with a known pattern.
- Bluetooth dropouts under load: test motors one at a time during bring-up. Activating many motors together caused voltage drops and ESP32 Bluetooth disconnections in the prototype.
- Bluetooth identification or connection issues: use the included firmware variant. If problems recur, inspect the BLE configuration and capture serial output during startup.

## Author and license

**Spandan Choudhury** · Electronics engineering internship at BAMIGOS VR LLP · [@BeamCruzer](https://github.com/BeamCruzer)

The original hardware files and I²C scanner are published under [MIT](LICENSE). The included Senseshift firmware has a separate GPL-3.0 license inside its ZIP.
