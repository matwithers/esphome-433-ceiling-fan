# Plan

Replace the recorded signals in the legacy code with a small message generator, sent through ESPHome's built-in [`cc1101` component](https://esphome.io/components/cc1101/). The controller will also listen to the original remotes, so Home Assistant stays in step with them.

## What changes from the legacy code

The legacy controller worked about 95% of the time. These are the known weak points:

- **Fixed counter.** Each button always sends the same counter value, while the remote changes it on every press.
- **Damaged recordings.** The Light off and Light DW signals contain corrupted messages, and most others end partway through a message.
- **Slow light commands.** Light on and off repeat a 250 ms recording 8 times, taking about 2 seconds.
- **Dropped presses.** A press made while another is being sent is discarded.
- **Carrier setting.** The legacy code uses a 50% carrier, which is meant for infrared. ESPHome specifies [100% for 433 MHz](https://esphome.io/components/remote_transmitter.html).
- **Fan restart.** Turning the fan on at its previous speed sends nothing.
- **Missing buttons.** Sleep and the three timers were recorded but never added.

## Proposed files

```text
ceiling-fan.yaml            device name, Wi-Fi, pins, list of fans
packages/
  base.yaml                 logging, API, updates
  radio-cc1101.yaml         SPI, radio, transmitter, receiver
  fan-remote.yaml           counter, sending, receive handling
  fan-entities.yaml         fan, light and button entities
components/fan_protocol.h   encode and decode, no ESPHome dependency
tests/                      checks the protocol against the recordings
```

Each fan is one package entry with its own name, address and counter. All fans share one send queue, so commands never overlap on the radio.

A trial configuration with one radio and three fans passed ESPHome 2026.12.1's configuration check and code generation for the ESP32-S3. It has not been compiled or run, and it is not in this repository.

## Home Assistant entities

| Entity | Behaviour |
| --- | --- |
| Fan | On, off and 6 speeds |
| Light | On and off |
| Light colour | WW, NW or DW |
| Buttons | Dim up, dim down, reverse, sleep, and timers for 1, 3 and 6 hours |

Dimming and reverse are buttons because the messages carry no brightness level or direction.

## Three fans

One fan is installed and two more are planned. One controller can run all three if it reaches every room and each remote has its own address.

Record a few presses from each new remote **before installing its fan**, and compare the first three bytes:

- **Different:** each fan gets its own entry.
- **The same:** one remote would control every fan in range. Look for a pairing or address setting in the fan manual before mounting the fans.

If one controller cannot reach every room, add a second using the same packages.

## Build stages

1. **Protocol code and tests.** Pass: the recordings decode and all 19 commands can be rebuilt. No hardware needed.
2. **Receive with the CC1101.** Pass: presses from all three remotes decode cleanly, and their addresses are compared.
3. **Send one command.** Pass: Light on and off work 20 times out of 20.
4. **Test the counter.** Send dim up twice with the same counter, then twice with a changing one.
5. **Add the entities.** Pass: every button works from Home Assistant, including quick presses in a row.
6. **Follow the remotes.** Pass: using a remote updates Home Assistant without triggering another send.

The legacy controller can stay in service until stage 5 passes.

## Risks

- **Transmitting.** Several people report a CC1101 that [receives a fan remote but does not control the fan](https://community.home-assistant.io/t/cc1101-esp32-esphome-2026-5-1-ceiling-fan-rf-433mhz-signal-captured-but-transmit-not-working/1013275). The [legacy transmitter](hardware.md#legacy-hardware) is the fallback, and only the radio package would change.
- **Repeated messages.** Another project found its fan [ignored a message identical to the last one](https://community.home-assistant.io/t/cc1101-native-component-tx-only-works-immediately-after-rx-of-real-remote-esphome-2026-6-4/1016328). This is untested here.
- **Update order.** ESPHome 2026.12 needs [Home Assistant 2026.9 or newer first](https://community.home-assistant.io/t/esphome-2026-12-0-esp-idf-6-by-default-and-leaner-esp8266-builds-esphome-smart-home-made-simple/1040040). Otherwise entities on updated devices are removed and recreated.
- **State drift.** The fan sends nothing back, so a missed message leaves Home Assistant wrong until the next command.

## Open questions

- Did repeated dim presses work with the legacy controller?
- What is printed on the metal can of the legacy transmitter, R433A or R315A?
- Which ESP32-S3 board will be used?
- Do the two new remotes have different addresses?
- Can one controller reach all three rooms?
