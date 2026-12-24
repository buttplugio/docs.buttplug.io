---
title: Perifit Protocol
brand: perifit
transport: btle
---

# Perifit Protocol

## Introduction

The Perifit is a Bluetooth LE pelvic floor trainer. It is a sensor rather than an actuator, so there is nothing to drive: it reports pressure from two strain gauges and that is the whole interface. The hardware is built on a Nordic nRF52. Later models, sold as Perifit Plus and Perifit Care+, add an accelerometer.

Most of what follows was recovered from the official Perifit Care Android app, version 4.168.0. That app splits the work in two. A React Native layer owns Bluetooth, parses the pressure packet and forwards raw readings to a Unity layer, which owns all of the signal processing and the games. The formulas below come from the React Native Hermes bundle and from the Unity IL2CPP library. The gram conversion and the force calculation were checked against labelled sample data shipped inside the app itself, 33,543 rows in total, and reproduce it to within 5e-11.

## BLE Profile

All UUIDs are 16-bit forms of `0000xxxx-0000-1000-8000-00805f9b34fb`.

```yaml
ble_names:
  - "Perifit_o)"
  - "Perifit_DFU"
services:
  - uuid: "0xaa40"
    characteristics:
      - uuid: "0xaa41"
        properties: [notify]
        role: rx
        description: "Pressure sensor data, two 16-bit channels"
  - uuid: "0x180a"
    characteristics:
      - uuid: "0x2a24"
        properties: [read]
        role: rx
        description: "Model number"
      - uuid: "0x2a25"
        properties: [read]
        role: rx
        description: "Serial number / MAC"
      - uuid: "0x2a26"
        properties: [read]
        role: rx
        description: "Firmware revision"
      - uuid: "0x2a27"
        properties: [read]
        role: rx
        description: "Hardware revision"
  - uuid: "0x180f"
    characteristics:
      - uuid: "0x2a19"
        properties: [read]
        role: rx
        description: "Battery level"
  - uuid: "0xfff0"
    characteristics:
      - uuid: "0xfff2"
        properties: [read]
        role: rx
        description: "MAC address (Perifit Plus)"
      - uuid: "0xfff3"
        properties: [notify]
        role: rx
        description: "Accelerometer (Perifit Plus)"
      - uuid: "0xfff5"
        properties: [write]
        role: tx
        description: "Accelerometer status (Perifit Plus)"
```

There is no pairing, bonding, authentication or encryption, and nothing has to be written to start the stream. Connect, subscribe to `0xaa41`, and pressure data arrives.

The official app scans without a service filter and picks out devices by advertised name. It does a case-insensitive substring match against `Perifit`, `Urgo`, `Urg0`, `Perifit_DFU`, `Simple BLE`, `SimpleBLE` and `HHTrainer`. The name `Perifit_o)` comes from the original report; the trailing bracket is genuine. In firmware update mode the device advertises as `Perifit_DFU` instead.

## Sensor Data

The pressure characteristic sends 4 bytes. The app ignores any packet of 3 bytes or fewer.

```
R1 = (b[0] << 8) + b[1]     # big-endian uint16, sensor 1
R2 = (b[2] << 8) + b[3]     # big-endian uint16, sensor 2
```

The app calls these R1 and R2 rather than base and tip. Sensor 2 appears to be the deeper one, used for abdominal pressure, judging by its role in the app's contraction quality calculation.

Notifications arrive at roughly 6.7 Hz.

The values are raw ADC counts, not a physical unit, and they do not have a fixed polarity: squeezing may push a reading up or down depending on how the probe sits. The app detects and corrects for inverted contractions. Readings between 99 and 3130 appear in the app's own sample recordings, and its dynamic calibration clamps the working maximum at 4000, which is consistent with the earlier report of values up to about `0x1378`.

## Converting readings to grams

The same curve appears in the React Native bundle as `adcToGrams` and in Unity as `Perifit.Helper.AdcToGrams`, evaluated in double precision:

```
grams(adc) = (-0.260259 - (0.000230763 * adc) ** 1.73765) * (683.25 - adc)
```

Two things to be aware of. The curve is not monotonic across its whole domain, and it crosses zero at ADC 683.25, so low readings produce negative gram values. That is expected rather than a bug, because everything downstream works on differences from a relaxed baseline, clamped at zero, so the absolute sign never reaches the user.

On Perifit Plus the result is multiplied by a remote configuration value, `perifit_plus_grams_multiplier`. It is a plain linear scale on the gram figure, so any ratio cancels it out.

### Factory calibration

A second path exists for per-probe factory calibration:

```
grams(adc) = A * exp(B * adc)
```

`A` and `B` are fetched per probe from Perifit's own backend as `A1`, `B1`, `A2`, `B2`, and are used only when a remote configuration flag enables them. Values seen in sample data are `A = 30.78, B = 0.001387` for sensor 1 and `A = 50.83, B = 0.000999` for sensor 2. Without access to that backend the default curve above is the one to use, and it is what the shipped sample recordings were produced with.

## Filtering

The app smooths each channel with its own 1-D Kalman filter, initialised from the first sample:

```
Q = 0.8    R = 3    P0 = 0.01    X0 = first raw sample

predict:  P += Q
update:   K = P / (P + R);  X += K * (z - X);  P *= (1 - K)
```

Note that `Q` and `R` are used directly as variances and are not squared. This reproduces the app's own filtered output to within 0.008 to 0.019 ADC counts on average. These values come from remote configuration, so treat them as the current defaults rather than fixed constants.

## Force and contraction strength

Force in grams, and the 0 to 1 ratio the games are driven from:

```
F     = max(0, grams(filtered) - grams(Min))
gap   = max(0, grams(Max) - grams(Min))
ratio = gap == 0 ? 0 : clamp(F / gap, 0, 1)
```

Both are worked out in grams, not in ADC counts, which matters: fitting a straight line through raw ADC values will not reproduce the app's numbers. `Min` is a baseline captured while the user is relaxed. During relax phases the app lets `Min` follow the filtered signal by exponential smoothing with a constant of 1/6.8 per sample, caps how far it can move in one step, and sets `Max` to `min(Min + gap, 4000)`.

The app's own calibration routine asks for a maximum squeeze and treats calibration as complete once it has seen at least one contraction of 10 g.

## Perifit Plus accelerometer

The accelerometer notifies on `0xfff3` with at least 6 bytes: `x`, `y`, `z` as little-endian int16 at offsets 0, 2 and 4. The app adds a per-device offset to the result. It is enabled through `0xfff5`, and the bundle carries the constants `CMD_ACCELEROMETER_CHS = 0x10` and `NEW_ACCELEROMETER_STATUS = 2`, but the exact write sequence was not traced.

## Firmware

Firmware updates use Nordic DFU. Version strings include `PERIFIT_V07` and `PERIFIT_V08`, the hardware identifies itself as `PERIFIT_HW_NRF52`, and firmware images are named along the lines of `perifit_classic_v39.bin`.

## Notes

A client that only wants a usable strength reading needs very little: connect, subscribe to `0xaa41`, parse the two big-endian 16-bit values, run the gram conversion, and subtract a baseline taken while relaxed. The Kalman filter is worth adding because the raw signal is noisy, but it is five lines.

The game-specific parts were not recovered and are not needed for this. Each game in the official app computes its own on-screen progress value and its own contraction detection, and the thresholds for those live in remote configuration rather than in the app package.

## Sources

- [GitHub Issue (stpihkal#171)](https://github.com/buttplugio/stpihkal/issues/171), the original report of the service and packet layout
- Perifit Care for Android 4.168.0: React Native Hermes bundle and Unity IL2CPP library
- Perifit's own support documentation, which directs users to a custom service beginning `0000AA40` when troubleshooting with a BLE scanner
