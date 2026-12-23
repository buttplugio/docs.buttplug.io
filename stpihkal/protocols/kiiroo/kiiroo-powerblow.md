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
| 0x1600 | 0x1602 | read | Unused, reads empty |
| 0x1700 | 0x1701 | write | OTA firmware data, see below |
| 0x1700 | 0x1702 | read, write, notify | OTA control, see below (read `00` = idle) |
| 0x1900 | 0x1901 | read | LED state readback, see below |
| 0x1900 | 0x1902 | write | LED init, see below |
| 0x1900 | 0x1903 | read, notify | Status byte, reads `00` |
| 0x180F | 0x2A19 | read, notify | Battery, 1 byte, percentage |
| 0x180A | 0x2A26 and others | read | Device information, see below |

The uses below marked "firmware 30.0" were read from the official firmware
binary (ESP32-C3, NimBLE), which reports itself as firmware `30.0`.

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
pressure reading was found. In the firmware the intensity byte sets a
PWM duty on the pump motor; the second byte only sets how long it runs.

Suction stays after the pump stops, until it is released.

In firmware 30.0, a write received while the pump is still running sets
the new intensity at once and restarts the run timer. It does not stop
and restart the motor, so repeated writes do not make it stutter. So
sending the command again before the time runs out keeps the pump going
smoothly at the latest intensity, which matches
[the original notes](https://github.com/buttplugio/docs.buttplug.io/issues/9).
Overlapping short run times (for example `II 0x0E`, 0.7 s, resent every
0.45 s) are a safe way to hold suction while limiting how long the pump
keeps running if the connection drops.

## Release

Send 2 bytes to 0x1402, in the same format:

```
0xFF 0xTT
```

The second byte is the time the valve is open, in the same 50 ms steps.
In firmware 30.0 the first byte sets a PWM duty on the release valve
(solenoid), the same way the first suction byte sets the pump duty. The
official app sends `0xFF` (full). Short times such as `0xFF 0x01` do
release suction, but how much one short release lets out has not been
measured.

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

In firmware 30.0 the LED has red, green and blue channels only. The
fourth byte has no color effect: `00 00 00 FF` is off because red, green
and blue are all zero, not because of a white or brightness channel.

## Init

The original notes list an init command, `00 32 00 00 00` to 0x1902.
Suction, release, buttons and battery all worked without it, but the
LED did not change color until it was sent.

0x1901 read `00 00 00 00 00` before the init command and
`00 32 00 00 00` after it.

In firmware 30.0 the init command is 5 bytes. Each byte is a channel
enable: `0x32` turns that channel on, `0x00` off. `00 32 00 00 00`
enables one channel, which is what lets the LED change color. The state
is kept in RAM, not saved, so a power cycle clears it and the init must
be sent again on each connect. 0x1901 is built from the live channel
state, so it reflects the current enables rather than echoing the raw
bytes written.

## Device Information

The 0x180A service returns these fixed strings in firmware 30.0:

| Characteristic | Value |
|----------------|-------|
| 0x2A24 Model Number | `FeelChip-SX-SUC` |
| 0x2A29 Manufacturer | `Feel Robotics` |
| 0x2A25 Serial Number | `Version 4` |
| 0x2A27 Hardware Revision | `VA.4` |
| 0x2A26 Firmware Revision | `30.0` |

0x2A23 (System ID) returns a fixed 27-byte text string that is a
developer credit, not a real system ID.

## Firmware Update

Service 0x1700 carries a standard ESP-IDF over-the-air update, using
NimBLE. 0x1701 takes the firmware image data in chunks (write). 0x1702
is the control characteristic: a one byte command starts the update, and
a read returns the current state (`00` when idle). The image is checked
with a SHA-256 over its contents; no code-signing check was found in the
firmware, and the shipped image is not signed. Do not write to these
characteristics unless you are driving an update.

## Provenance

The suction, release, LED and init commands were first documented by
denialtek in [issue #9](https://github.com/buttplugio/docs.buttplug.io/issues/9).
The characteristic table, button data and connection behavior were
recorded from a PowerBlow R1 in December 2026. The pump and valve timing,
the LED and init behavior, the device-information strings and the update
service were then read from the official firmware (reported version
`30.0`) to confirm and fill in those details.
