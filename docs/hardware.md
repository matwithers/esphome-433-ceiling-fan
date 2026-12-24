# Hardware

The CC1101 wiring on this page has not been tested yet.

## Parts

- **Controller:** an ESP32-S3 board. The exact board is not chosen.
- **Radio:** a generic blue CC1101 433 MHz module with an SMA antenna and an 8-pin header. The seller lists a supply range of 1.8 to 3.6 V.
- **Optional:** a second ESP32 and CC1101 as a listener, to check what the controller really sends.

## Proposed wiring

ESPHome [recommends separate transmit and receive pins](https://esphome.io/components/cc1101/) for the CC1101.

| CC1101 signal | ESP32-S3 pin | Purpose |
| --- | --- | --- |
| VCC | 3.3 V | Power |
| GND | GND | Ground |
| SCK | GPIO12 | SPI clock |
| MISO | GPIO13 | SPI data from the radio |
| MOSI | GPIO11 | SPI data to the radio |
| CSN | GPIO10 | SPI select |
| GDO0 | GPIO4 | Transmit |
| GDO2 | GPIO5 | Receive |

## Before powering on

- Use 3.3 V only. **5 V can destroy the CC1101.**
- Match wires to the labels printed on the module, because pin order varies between CC1101 boards.
- Check that these GPIO numbers are free on the ESP32-S3 board being used.
- Fit the antenna before transmitting.

## Legacy hardware

The earlier version used a standard ESP32 board with a basic 433 MHz transmitter and receiver kit, sold by DollaTek:

- **Transmitter:** FS1000A type, on GPIO26. It controlled the fan about 95% of the time.
- **Receiver:** the matching 4-pin board, on GPIO27. It made the recordings.

The fan and this kit both use 433 MHz. The transmitter is a possible fallback if the CC1101 cannot control the fan, and the receiver could check what the CC1101 sends.

## Fan controller

This section comes from photos of the installed fan's receiver and motor controller. Nothing here has been measured.

| Item | Detail |
| --- | --- |
| Receiver model | EH-LVMA001 |
| Input | 220-240 V AC, 50 Hz, 300 mA max |
| Motor output | 24 V DC, 38 W max |
| Light output | 480 mA, 24 W max |
| Motor board | EM-T15P001, dated 20231215 |
| Motor control chip | LKS 32MC077EM8S8, with three TM4614A chips beside it |

### What the photos suggest

- **Light:** there are two matching driver boards and outputs marked `LEDW` and `LEDY`. This fits a light that mixes two sets of LEDs, probably cool and warm white, to make the WW, NW and DW settings.
- **Buzzer:** a round black part looks like a buzzer. If the fan beeps when it accepts a command, that would be a quick way to test sending.
- **Radio receiver:** a small separate board with an antenna wire, a metal-can part that looks like a crystal, and one small chip. It has only about three solder joints to the main board, which would fit power, ground and one data line. It probably passes the raw signal on, and the microcontroller board decodes it.
- **Microcontroller board:** the plug-in board next to the radio receiver. Its pads are marked `PWM1`, `PWM2`, `RX`, `TX`, `GND`, `D/R`, `C/B` and `5V`. `PWM1` and `PWM2` match the marks beside the two light driver boards. `RX` and `TX` may be a serial link to the motor board or a programming port. They do not appear to be the radio connection.
- **Tuning:** a crystal-based receiver may accept only a narrow range of frequencies. If the CC1101 sends clean messages that the fan ignores, try small steps either side of 433.92 MHz.
- **Remote address:** the photos do not show how the receiver is matched to its remote.

### Safety

**Do not open, probe or connect anything to this unit while it is wired to the mains.** It contains mains voltage, and its large capacitors can stay charged after the power is off. A USB lead from a computer to a live board could also be dangerous.

The project controls the fan by radio only, so the unit never needs to be opened. The internal connections are recorded for reference. Using them would need a separate decision and an electrical safety check, including proof that the low-voltage side is isolated from the mains.
