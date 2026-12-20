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

All characteristics listed here live under this service, including the
standard battery and firmware characteristics.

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

**Device Name Characteristic UUID**
```
00002a01-0000-1000-8000-00805f9b34fb
```
Write-only in practice. The official app uses it to rename the toy.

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
| 3 | Left motor intensity, 0x00-0x64 (0-100) |
| 4 | Right motor intensity, 0x00-0x64 (0-100) |
| 5 | See note below |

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

Byte 5 is not fully understood. The official app always sends 0x14
(20) in continuous mode, where Buttplug sends 0x00. Both are accepted
by the hardware. Values other than 0x00 and 0x14 have not been
reported.

To stop the motors, the official app writes a single 0x00 byte (mode
0x00, Stop) to 0x1801 instead of the full 6 byte packet. Buttplug
instead sends the continuous mode packet with both motor intensities at
0x00, which has the same effect.

## Write Mode

The official app writes with response on Android and without response
on other platforms. Buttplug writes with response.

## Provenance

The packet layout and mode table were recovered from the official
FeelConnect app (version 3.17.64) and are consistent with the Buttplug
implementation added in September 2025 by blackspherefollower. The
startup-threshold observation comes from KiirooLabs' Tri_Player
driver. The role of byte
5, and whether the pattern modes carry their parameters in bytes 1-2,
have not been verified against hardware.
