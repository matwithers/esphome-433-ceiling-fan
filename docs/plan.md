# Plan

Replace the recorded signals in the legacy code with a small message generator, sent through ESPHome's built-in [`cc1101` component](https://esphome.io/components/cc1101/). The controller will also listen to the original remotes, so Home Assistant stays in step with them.

## Decision: control by 433 MHz radio

**Decided 24 December 2026.** The controller will use 433 MHz radio rather than an ESP32 wired inside the fan.

The alternative was to place an ESP32 between the fan's [radio receiver and microcontroller boards](hardware.md#fan-controller). Radio was chosen because:

- the same controller can support other brands of fan and other 433 MHz devices
- one controller may cover several fans
- the mains-powered unit in the fan stays unopened and unmodified

The trade-off is that radio gives no confirmation from the fan, so Home Assistant's state can drift if a message is missed. [Listening to the remotes](#keeping-home-assistant-in-step-with-the-remote) reduces this.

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
ceiling-fan.yaml              device name, Wi-Fi, pins, list of fans
packages/
  base.yaml                   logging, API, updates
  radio-cc1101.yaml           SPI, radio, transmitter, receiver
  send-queue.yaml             one shared queue for all fans
  entities/                   fan, light and button building blocks
  remotes/
    eh-lvma001.yaml           the current remote: its protocol, commands and entities
components/fan_protocols/
  eh_lvma001.h                encode and decode for the current remote
tests/                        checks each protocol against its recordings
```

The files are named after the [EH-LVMA001 receiver](hardware.md#fan-controller) in the installed fan.

Each fan is one package entry with its own name, remote type, address and counter. All fans share one send queue, so commands never overlap on the radio.

## Supporting other fans and remotes

Supporting another brand should mean adding files, not changing the radio, the queue or existing fans. The design has four separate layers:

| Layer | Knows about | Changes for a new brand? |
| --- | --- | --- |
| Radio | Pins, frequency, sending and receiving pulses | No, if the brand uses on-off keying near 433 MHz |
| Protocol | Turning a command into pulses, and pulses into a command | Only if the message format is new |
| Remote | Command numbers and which buttons exist | Yes, one new file |
| Entities | Home Assistant fan, light and buttons | Only for a feature not seen before |

The layers pass named commands such as `speed_3` or `light_on`. Command numbers, counters and checksums stay inside the remote and protocol files. A remote lists only the features it has, so a 3-speed fan with no light shows no extra entities.

To add a brand:

1. Record every button several times, as was done for the current remote.
2. Work out the message format, and reuse an existing protocol file if it matches.
3. Add the remote file, plus a protocol file if needed.
4. Add its recordings to the tests.

Limits to expect:

- **Other bands:** these modules are built for 433 MHz. A 315 MHz or 868 MHz remote needs a different module.
- **Different frequencies:** the radio listens on one frequency at a time, so it could miss presses from a remote on another one.
- **Secure remotes:** remotes with encrypted rolling codes may not be possible to support.

The first version will include only the current remote. The layer boundaries will be in place from the start, but anything more general waits until there is a second remote to test it with.

A trial configuration with one radio and three fans passed ESPHome 2026.12.1's configuration check and code generation for the ESP32-S3. It has not been compiled or run, and it is not in this repository.

## Home Assistant entities

| Entity | Behaviour |
| --- | --- |
| Fan | On, off and 6 speeds |
| Light | On and off |
| Light colour | WW, NW or DW |
| Buttons | Dim up, dim down, reverse, sleep, and timers for 1, 3 and 6 hours |
| Correction switch | Changes the state in Home Assistant without sending |

Dimming and reverse are buttons because the messages carry no brightness level or direction.

## Keeping Home Assistant in step with the remote

**Requirement:** if someone uses the original remote, Home Assistant must show the change. For example, if Home Assistant turns the light on and the remote turns it off, Home Assistant must show it as off.

The CC1101 listens whenever it is not sending. Each valid message is matched to a fan by its address, and updates that fan's state **without sending anything**.

### What each button tells us

| Buttons | Effect on the state in Home Assistant |
| --- | --- |
| Light on, Light off | Definite: sets the light on or off |
| Speeds 1 to 6, Fan off | Definite: sets the speed, or off |
| WW, NW, DW | Definite colour. Whether they also turn the light on needs testing |
| Timers 1, 3 and 6 h | Start a matching countdown, then show the fan as off. What the timer turns off needs testing |
| Sleep | Unknown until tested |
| Reverse | One message for both directions, so probably a toggle. A missed press would leave the direction wrong |
| Dim up, Dim down | Relative steps, so no brightness percentage can be shown reliably |

Light and fan on/off are the reliable part. If a press is missed, the next definite command from either side puts the state right.

### Rules

- **Count each press once.** One press sends at least 5 copies of a message. Copies with the same command and counter that arrive close together are one press.
- **Check before trusting.** Ignore messages with a bad checksum or an unknown address.
- **Follow the counter.** After hearing the remote, the controller continues from the remote's counter value. This avoids sending a message identical to the last one the fan heard. A gap in the remote's own counter can also be logged as a likely missed press.
- **Send sparingly.** The radio cannot listen while sending, about a quarter of a second per command at 5 messages. A remote press at that moment can be missed, so commands are kept short.
- **Restore quietly.** After an ESP32 restart, show the last saved state and send nothing.
- **Allow manual correction.** Each fan gets a "Correct state without sending" switch. While it is on, changes in Home Assistant update the state only. It turns itself off after a short time.

### What it cannot know

- Presses made while the ESP32 is off, out of range or sending.
- A power cut to the fan, for example at a wall switch. How the fan starts up afterwards needs testing.
- Whether the fan acted on a command, because it sends nothing back.

## Three fans

One fan is installed and two more are planned. One controller can run all three if it reaches every room and each remote has its own address.

Record a few presses from each new remote **before installing its fan**, and compare the first three bytes:

- **Different:** each fan gets its own entry.
- **The same:** one remote would control every fan in range. Look for a pairing or address setting in the fan manual before mounting the fans.

If one controller cannot reach every room, add a second using the same packages.

## Build stages

1. **Protocol code and tests.** Set up the layers with the current remote as the first entry. Pass: the recordings decode and all 19 commands can be rebuilt. No hardware needed.
2. **Receive with the CC1101.** Pass: presses from all three remotes decode cleanly, and their addresses are compared.
3. **Send one command.** Pass: Light on and off work 20 times out of 20.
4. **Test the counter.** Send dim up twice with the same counter, then twice with a changing one.
5. **Add the entities.** Pass: every button works from Home Assistant, including quick presses in a row.
6. **Follow the remotes.** Pass: every definite button updates the right fan in Home Assistant 20 times out of 20, without triggering a send. Also test Sleep, the timers, Reverse, the colour buttons and a power cut, and record what the fan does.

The legacy controller can stay in service until stage 5 passes.

## Risks

- **Transmitting.** Several people report a CC1101 that [receives a fan remote but does not control the fan](https://community.home-assistant.io/t/cc1101-esp32-esphome-2026-5-1-ceiling-fan-rf-433mhz-signal-captured-but-transmit-not-working/1013275). The [legacy transmitter](hardware.md#legacy-hardware) is the fallback, and only the radio package would change.
- **Repeated messages.** Another project found its fan [ignored a message identical to the last one](https://community.home-assistant.io/t/cc1101-native-component-tx-only-works-immediately-after-rx-of-real-remote-esphome-2026-6-4/1016328). This is untested here.
- **Update order.** ESPHome 2026.12 needs [Home Assistant 2026.9 or newer first](https://community.home-assistant.io/t/esphome-2026-12-0-esp-idf-6-by-default-and-leaner-esp8266-builds-esphome-smart-home-made-simple/1040040). Otherwise entities on updated devices are removed and recreated.
- **State drift.** Listening to the remotes removes the main cause, but a missed press still leaves Home Assistant wrong until the next definite command.

## Open questions

- Do the two new fans use the same EH-LVMA001 receiver?
- Does the fan beep when it accepts a command?
- Did repeated dim presses work with the legacy controller?
- Is the fan ever switched off at the wall, and what state does it come back in?
- Which ESP32-S3 board will be used?
- Do the two new remotes have different addresses?
- Can one controller reach all three rooms?
