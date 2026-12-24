# Remote protocol

Worked out from the recordings in [`legacy-code/button captures/`](../legacy-code/button%20captures/), which come from one remote. All 19 recorded buttons use the same format. Of 311 full messages recovered from the files, 304 pass the checksum. The other 7 are reception errors.

## Message format

Each message is 5 bytes, sent most significant bit first.

| Byte | Value | Meaning |
| --- | --- | --- |
| 1 to 3 | `38 F7 04` | The same in every recording, so probably the remote's address |
| 4, top 6 bits | See [Commands](#commands) | Command |
| 4, low 2 bits | 0 to 3 | Press counter |
| 5 | Byte 1 XOR byte 2 XOR byte 3 XOR byte 4 | Checksum |

The counter goes down by 1 on each press, wrapping from 0 to 3. All buttons share it. Every message within one press carries the same counter value.

### Example

Light on, with the counter at 2:

```text
byte 4   = (31 << 2) | 2                = 0x7E
checksum = 0x38 ^ 0xF7 ^ 0x04 ^ 0x7E    = 0xB5
message  = 38 F7 04 7E B5
```

## Commands

Byte 4 is shown for counter values 3 down to 0.

| Button | Command | Byte 4 |
| --- | --- | --- |
| Fan off | 4 | `13` `12` `11` `10` |
| Speed 1 | 16 | `43` `42` `41` `40` |
| Speed 2 | 43 | `AF` `AE` `AD` `AC` |
| Speed 3 | 39 | `9F` `9E` `9D` `9C` |
| Speed 4 | 8 | `23` `22` `21` `20` |
| Speed 5 | 32 | `83` `82` `81` `80` |
| Speed 6 | 35 | `8F` `8E` `8D` `8C` |
| Reverse | 20 | `53` `52` `51` `50` |
| Light on | 31 | `7F` `7E` `7D` `7C` |
| Light off | 47 | `BF` `BE` `BD` `BC` |
| Light WW | 27 | `6F` `6E` `6D` `6C` |
| Light NW | 25 | `67` `66` `65` `64` |
| Light DW | 33 | `87` `86` `85` `84` |
| Dim up | 28 | `73` `72` `71` `70` |
| Dim down | 10 | `2B` `2A` `29` `28` |
| Sleep | 12 | `33` `32` `31` `30` |
| Timer 1 h | 7 | `1F` `1E` `1D` `1C` |
| Timer 3 h | 6 | `1B` `1A` `19` `18` |
| Timer 6 h | 5 | `17` `16` `15` `14` |

WW, NW and DW are the light colour buttons, named as in the recordings.

## Signal timing

The signal is on-off keyed (OOK). Times are in microseconds and are rounded from the recordings.

| Part | On | Off |
| --- | --- | --- |
| Start of a press, sent once | 8100 | 2450 |
| Start of each message | 7340 | 1085 |
| Bit 0 | 355 | 710 |
| Bit 1 | 710 | 355 |
| End of each message | 355 | 710 |

Messages follow each other directly, with no extra gap. The on and off times drift within a recording while each bit's total length stays near 1065. The likely cause is the old receiver adjusting its gain, so a transmitter should use the values above.

## Not yet known

- **Address:** whether the first three bytes differ between remotes. Only one remote has been recorded.
- **Repeats:** how many messages one press sends. It is at least 5, but the longest recordings stop at the recorder's 384-value limit, partway through the fifth.
- **Counter:** whether the fan ignores a message that repeats the last counter value.
- **Held buttons:** what the remote sends while a dim button is held.
- **Frequency:** the exact carrier frequency. The recordings contain timing only. 433.92 MHz is assumed, because the legacy transmitter was sold as a 433 MHz part. [Its marking should be checked](hardware.md#check-the-transmitters-frequency).
