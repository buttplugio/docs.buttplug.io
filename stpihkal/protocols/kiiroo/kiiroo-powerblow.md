---
title: Kiiroo PowerBlow
brand: kiiroo
transport: btle
config_ref: kiiroo-powerblow.yml
---

# Kiiroo PowerBlow

The Kiiroo PowerBlow R1 is a suction device controlled over BLE. A pump
builds suction and a valve releases it. Each has its own
characteristic, and both take the same two byte packet.

Unless a section says otherwise, the details below were checked on one
unit: hardware `VA.4`, firmware `30.0`, model string `FeelChip-SX-SUC`.

## Bluetooth Details

The device advertises as `PowerBlow R1`.

| Service | Characteristic | Properties | Use |
|---------|----------------|------------|-----|
| 0x1400 | 0x1401 | write, notify | Suction |
| 0x1400 | 0x1402 | write, notify | Release |
| 0x1500 | 0x1500 | notify | Buttons |
| 0x1600 | 0x1601 | write, notify | LED color |
| 0x1600 | 0x1602 | read | Unknown, reads empty |
| 0x1700 | 0x1701 | write | Unknown |
| 0x1700 | 0x1702 | read, write, notify | Unknown, reads `00` |
| 0x1900 | 0x1901 | read | Reads back the init value, see below |
| 0x1900 | 0x1902 | write | Init, see below |
| 0x1900 | 0x1903 | read, notify | Unknown, reads `00` |
| 0x180F | 0x2A19 | read, notify | Battery, 1 byte, percentage |
| 0x180A | 0x2A26 and others | read | Device information |

All UUIDs are 16-bit UUIDs on the Bluetooth base UUID, for example
`00001401-0000-1000-8000-00805f9b34fb`. The button service and its
characteristic share the number 0x1500.

No characteristic lists write without response, so use write with
response.

## Suction

Send 2 bytes to 0x1401:

```
0xII 0xTT
```

- `II`: pump intensity, 0x01-0xFF. The official app starts at 0x80.
- `TT`: how long the pump runs, in steps of 50 ms. 0x01 is 50 ms, 0xFF
  is 12.75 s.

Intensity sets how hard the pump works, not a pressure to hold. No
pressure reading was found.

Suction stays after the pump stops, until it is released. According to
[the original notes](https://github.com/buttplugio/docs.buttplug.io/issues/9),
sending the command again before the time runs out keeps the pump going.

## Release

Send 2 bytes to 0x1402, in the same format:

```
0xFF 0xTT
```

The second byte is treated as the time the valve is open, in the same
50 ms steps. What the first byte does here is not known. Short times
such as `0xFF 0x01` do release suction, but how much one short release
lets out has not been measured.

## Status Notifications

0x1401 and 0x1402 both send a 1 byte notification after a command:
`FF` when a command is accepted, and `00` shortly after the pump was
told to stop. This suggests busy and idle, but it was only seen in one
short test.

## Buttons

The device has up and down buttons and one power button. Subscribe to
0x1500 to get a 4 byte notification each time one is pressed or let go:

| Event | Data |
|-------|------|
| Up pressed | `01 FF 00 00` |
| Up let go | `01 00 00 00` |
| Down pressed | `02 00 FF 00` |
| Down let go | `02 00 00 00` |
| Power pressed | `03 00 00 FF` |
| Power let go | `03 00 00 00` |

Byte 0 is the button that changed. Bytes 1, 2 and 3 are the states of
up, down and power. Pressing more than one at once has not been tested.

While connected and subscribed to 0x1500, the device did nothing with
up and down itself: they did not start suction or release it. The
connected software has to act on the notifications.

A short press of the power button left the device on and connected, so
software can use it as a release button. Holding it for 7 to 8 seconds
switched the device off. The press is reported at the start of the hold,
which gives software time to release suction first.

## Losing the Connection

Suction can remain when the connection drops. On the tested unit,
neither up and down nor switching the device off released it afterwards.
Software should:

- Release before disconnecting.
- Reconnect and release after an unexpected disconnect.
- Send short run times, repeated as needed, so that the pump stops soon
  after a lost connection.

After being switched off and on again, the device accepted a new
connection without being put in pairing mode.

## LED

The original notes give the format for 0x1601 as 4 bytes, `RR GG BB WW`,
and suggest the last may be brightness.

Send the init command below first. Without it, the tested unit accepted
LED writes but stayed blue. After it, `FF 00 00 00` showed red,
`00 FF 00 FF` green and `00 00 FF FF` blue.

The last byte does not need to be set: red showed with it at `00`.
`00 00 00 FF` turned the LED off, so it did not act as a white channel.

## Init

The original notes list an init command, `00 32 00 00 00` to 0x1902.
Suction, release, buttons and battery all worked without it, but the
LED did not change color until it was sent.

0x1901 read `00 00 00 00 00` before the init command and
`00 32 00 00 00` after it, so it appears to return the last value
written to 0x1902.

## Provenance

The suction, release, LED and init commands were first documented by
denialtek in [issue #9](https://github.com/buttplugio/docs.buttplug.io/issues/9).
The characteristic table, button data and connection behavior were
recorded from a PowerBlow R1 in December 2026.
