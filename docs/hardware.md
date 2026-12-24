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

## Legacy wiring

The earlier version used a standard ESP32 board, with a transmitter on GPIO26 and a receiver on GPIO27.
