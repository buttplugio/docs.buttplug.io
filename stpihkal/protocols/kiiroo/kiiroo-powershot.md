---
title: Kiiroo PowerShot
brand: kiiroo
transport: btle
config_ref: kiiroo-powershot.yml
---

# Kiiroo PowerShot

The Kiiroo PowerShot is a two-motor vibrator controlled over BLE. A
single characteristic handles both motors, addressed by byte position
in the control packet. The official FeelConnect app also supports
pattern playback on the same characteristic; only the continuous mode
is used by Buttplug.

## Bluetooth Details

**Service UUID**
```
00001400-0000-1000-8000-00805f9b34fb
```

Everything is under this one service, including battery and firmware.
There is no separate Battery (0x180F) or Device Information (0x180A)
service, unlike the related [PowerBlow](kiiroo-powerblow.md). This was
checked on one unit: hardware `PowerShot v1.2`, firmware `3.3.3`.

| Characteristic | Properties |
|----------------|------------|
| 0x1801 | write, notify |
| 0x2A19 | read, notify |
| 0x2A24, 0x2A25, 0x2A26, 0x2A27, 0x2A29 | read |
| 0x1702 | read, write, notify |
| 0x1501, 0x1502, 0x1701, 0x1802, 0x2A01 | write |

In the official firmware (reported version `3.3.3`), 0x1701 and 0x1702
are the firmware update characteristics (see Firmware Update below):
0x1701 takes the image data and 0x1702 is the control characteristic,
which reads `00` when idle. The uses of 0x1501, 0x1502, 0x1802 and
0x2A01 are not known; they are not used for continuous vibration. Do not
write to them blind.

**Motor Control Characteristic UUID**
```
00001801-0000-1000-8000-00805f9b34fb
```

**Battery Characteristic UUID**
```
00002a19-0000-1000-8000-00805f9b34fb
```
1 byte, battery percentage.

**Firmware Version Characteristic UUID**
```
00002a26-0000-1000-8000-00805f9b34fb
```
Read by the official app for its firmware display.

## Motor Command

Motor control is a 6 byte packet written to 0x1801:

```
0x01 0x00 0x00 0xLL 0xRR 0x00
```

| Byte | Meaning |
|------|---------|
| 0 | Mode (see below) |
| 1 | Pattern parameter, 0x00 in continuous mode |
| 2 | Pattern parameter, 0x00 in continuous mode |
| 3 | Motor 1 intensity, 0x00-0x64 (0-100) (Buttplug feature index 0) |
| 4 | Motor 2 intensity, 0x00-0x64 (0-100) (Buttplug feature index 1) |
| 5 | See note below |

Which physical motor is motor 1 has not been confirmed. In firmware
3.3.3 the two intensity bytes drive two independent motor channels (each
its own PWM output with hardware ramping), not one shared level. This
fits the measured result that the two motors start at different levels.

Byte 0 selects the mode. The official app defines the following modes:

| Value | Mode |
|-------|------|
| 0x00 | Stop |
| 0x01 | Continuous |
| 0x02 | Sine |
| 0x03 | Saw |
| 0x04 | Pulse |
| 0x05 | Cycle |
| 0x06 | Reverse Pulse |

Buttplug only uses continuous mode (0x01), with the two motor
intensities in bytes 3 and 4. Intensity ranges from 0x00 (off) to
0x64 (100%), matching the 0-100 scale the app uses for motor values.

One practical note: the motors do not appear to spin below roughly
40% intensity. KiirooLabs' Tri_Player driver maps its 1-100 API range
to wire values 40-100 (zero stays off) to account for this startup
threshold. Buttplug currently passes levels straight through, so low
settings may do nothing on a real unit.

On one unit (hardware v1.2, firmware 3.3.3), tested unloaded in steps of
5, motor 1 started between 20 and 25 and motor 2 between 30 and 35, so
the threshold may vary between motors and units.

Byte 5 is not fully understood. The official app always sends 0x14
(20) in continuous mode, where Buttplug sends 0x00. Both appear to be
accepted, since both the app and Buttplug drive the motors, but this
has not been tested on hardware. Values other than 0x00 and 0x14 have
not been reported.

To stop the motors, the official app writes a single 0x00 byte (mode
0x00, Stop) to 0x1801 instead of the full 6 byte packet. Buttplug
instead sends the continuous mode packet with both motor intensities at
0x00. Both should stop the motors; the single-byte form has not been
tested on hardware.

## Write Mode

The official app writes with response on Android and without response
on other platforms. Buttplug writes with response.
On the tested unit, 0x1801 lists write but not write without response,
so write with response is the safe choice.

## Physical Button

The device has a button that runs the motors on its own. A short press
starts vibration; a long hold switches the device off. While connected,
the button does not notify on any characteristic, so software cannot see
the press or tell that the motors are running from the button.

In firmware 3.3.3 the button and the 0x1801 writes feed the same motor
state, so a stop command on 0x1801 (mode 0x00, or both intensities at
0x00) is expected to stop vibration that the button started. This was
read from the firmware and not yet confirmed on hardware.

## Firmware Update

In firmware 3.3.3, 0x1701 and 0x1702 carry a standard ESP-IDF
over-the-air update over NimBLE. 0x1701 takes the firmware image in
chunks (write). 0x1702 is the control characteristic: a one byte command
starts the update, and a read returns the current state (`00` when
idle). The image is checked with a SHA-256 over its contents; no
code-signing check was found, and the shipped image is not signed.

## Provenance

The packet layout and mode table were recovered from the official
FeelConnect app (version 3.17.64) and are consistent with the Buttplug
implementation added in September 2025 by blackspherefollower. The
startup-threshold observation comes from KiirooLabs' Tri_Player
driver. The role of byte
5, and whether the pattern modes carry their parameters in bytes 1-2,
have not been verified against hardware. The
characteristic table was read from a PowerShot in December 2026. The two
motor channels, the button behavior and the update characteristics were
then read from the official firmware (reported version `3.3.3`), which
also gives the model `PowerShot`, hardware `PowerShot v1.2` and firmware
`3.3.3` in its Device Information service.
