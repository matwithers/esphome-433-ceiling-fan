# esphome-433-ceiling-fan

Control 433 MHz RF ceiling fans from Home Assistant, using an ESP32 running [ESPHome](https://esphome.io/) and a CC1101 radio module.

## Status

Planning. There is no new firmware yet. The earlier transmit-only version is in [`legacy-code/`](legacy-code/), along with recordings of every button on the remote.

The recordings have been decoded: each button press is a short message with an address, a command, a counter and a checksum. The new version will generate these messages instead of replaying recordings. It will also listen to the original remotes, so Home Assistant shows changes made with them.

The design keeps the radio, the remote protocol and the Home Assistant entities separate, so other brands of fan can be added later.

## Documentation

| Page | Contents |
| --- | --- |
| [Protocol](docs/protocol.md) | Message format, command table and signal timing |
| [Hardware](docs/hardware.md) | Parts, proposed wiring and safety notes |
| [Plan](docs/plan.md) | Design, build stages, risks and open questions |

## Repository layout

| Path | Contents |
| --- | --- |
| `docs/` | Project documentation |
| `legacy-code/ceiling-fan-rf.yaml` | Earlier fan controller, which replays recorded signals |
| `legacy-code/rf-sniffer.yaml` | Earlier receiver configuration, used to record the remote |
| `legacy-code/fan_rf_synth_test.yaml` | Early experiment with cleaned-up timings |
| `legacy-code/button captures/` | Raw recordings, one file per button |

## Licence

See [LICENSE](LICENSE).
