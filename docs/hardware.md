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

Keep this hardware. It is a known working reference for checking what the CC1101 sends, and a fallback transmitter if the CC1101 cannot control the fan.

### Check the transmitter's frequency

The round metal can on an FS1000A sets its frequency and cannot be tuned. Read the marking on the real board:

- **R433A:** a 433.92 MHz part. The fan accepted it, so 433.92 MHz is a good starting point for the CC1101.
- **R315A:** a 315 MHz part. The fan would then probably use 315 MHz, and a CC1101 module built for 433 MHz would be a poor match.

The can in the seller's photo appears to read R315A although the listing says 433 MHz. It may be a stock photo.
