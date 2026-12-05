# Changelog

All notable changes to the SmartCoach Android SDK. The SDK is in beta; APIs may change between releases.

## 0.2.0-beta.10

### Fixed

- `startMeasuring` and `stopMeasuring` always send the command to a connected radar. Before, a
  start was skipped when the SDK already thought the radar was measuring, and a stop sent right
  after a start could be lost.
- A SmartCoach 1 stops measuring when it takes a new speed range. If the app's last command was
  `startMeasuring`, the SDK now starts it again afterwards, including when the range is sent at
  the same moment as the start.

### Changed

- `SmartCoachRadar.macAddress` for a SmartCoach 1 is now the address the radar reports once
  connected, as on iOS. Before it reports, it is the Bluetooth address.

## 0.2.0-beta.9

### Fixed

- `setMeasurementUnit` always sends the unit to the radar, as the iOS SDK does. It used to do
  nothing when the radar already reported that unit, but a SmartCoach 2 can report one unit
  while its display shows the other, which left the display in the wrong unit.

## 0.2.0-beta.8

### Fixed

- A SmartCoach 1 set to km/h now delivers speeds in km/h, as `MeasurementData` documents and
  as SmartCoach 2 radars and the iOS SDK already do. Before, it delivered the mph value the
  radar sends, labelled km/h. If your app worked around this by treating every SmartCoach 1
  speed as mph, convert with `measurement.converted(to = RadarMeasurementUnit.mph)` instead.

## 0.2.0-beta.7

### Fixed

- A SmartCoach 2 radar that is already set to km/h when it connects now reports km/h, and its
  speeds arrive converted to km/h. Before, the SDK only learned the unit when it changed, so
  those speeds arrived as unconverted mph values with an unknown unit.

## 0.2.0-beta.6

### Fixed

- Changing the speed range or sensitivity on a SmartCoach 1 no longer stops a measurement. The
  radar stops measuring when it takes new parameters; the SDK now starts it again once the
  radar accepts them if it was measuring before.

## 0.2.0-beta.5

### Added

- `SmartCoachRadar.supportsPrivacyMode`: whether the radar has privacy mode (SmartCoach 2
  only). Use it to show or hide the control.
- `SmartCoachRadar.isPrivacyModeEnabled`: the privacy mode the radar accepted on this
  connection. It is `false` on every new connection and after a drop, because the radar turns
  privacy mode off itself.

### Changed

- `setPrivacyMode` returns once the radar has accepted the command, not as soon as it is
  queued. It throws `commandFailed` if the radar rejects it or doesn't answer, and
  `noDeviceConnected` if the radar is lost first.
- `SmartCoachRadar` gained a constructor parameter, so code built against an earlier beta must
  be recompiled.

### Fixed

- The SmartCoach 2 freezes and disconnects listed as a known limitation in 0.2.0-beta.3 don't
  happen on radars with the current firmware.

## 0.2.0-beta.4

### Changed

- Radars advertising a `PR-` name are found by the scan, alongside `SC-` and `MM-`.
- SmartCoach 2 radars use a new customer ID and encryption key. Radars on firmware older than
  the `PR-` naming update no longer connect or report speeds; update their firmware.

## 0.2.0-beta.3

### Added

- `setPrivacyMode(enabled)` hides speeds on a SmartCoach 2 radar's display while the app keeps
  receiving them. Throws `featureNotSupported` on SmartCoach 1.

### Known limitations

- A SmartCoach 2 can freeze and drop the connection a few seconds after reporting a speed,
  with privacy mode on or off. This is in the radar firmware. The SDK reconnects on its own and
  the session reports the radar as connected, not measuring.

## 0.2.0-beta.2

### Fixed

- SmartCoach 2 radars connect. The SDK missed the radar's confirmation of the connection and
  gave up after the handshake timeout.
- SmartCoach 2 readings report the speed the radar displays, in the radar's unit. They were
  decoded wrongly and dropped.
- `setMeasurementUnit` on a SmartCoach 2 no longer throws `commandFailed` after the radar has
  switched. The radar doesn't announce the change, so the SDK now reads the unit back.

### Known limitations

- A SmartCoach 2 can drop the connection a few seconds after measuring starts: its Bluetooth
  stops responding while the radar keeps running. This is in the radar firmware. The SDK
  reconnects on its own and the session reports the radar as connected, not measuring.

## 0.2.0-beta.1

The first Android release. The API matches the iOS SDK 0.2.0-beta.1 name for name; the
differences below are the ones Android requires.

### Added

- `SmartCoach.configure`, `startScanning`, `stopScanning`, `connect`, `disconnect`,
  `startMeasuring`, `stopMeasuring`, `sessionStateStream`, `currentSessionState`,
  `getVersion`, as on iOS.
- Radar settings: `setMeasurementUnit`, `setSpeedRange`, `setSensitivity` with the
  validated value types `RadarSpeedRange` and `RadarSensitivity`. Calls wait for the
  radar's acknowledgement and throw `commandFailed` (4009) if it doesn't come.
- SmartCoach 1 and SmartCoach 2: discovery, connection, measuring, units and speed range.
  Sensitivity is SmartCoach 1 only. `startScanning(connectToLastPairedDevice = true)`
  connects to the radar this app last paired with as soon as it is found.
- The session follows the radar: measuring started or stopped from the radar's own
  trigger moves the session between `connected` and `measuring`.
- A connection that doesn't finish authenticating within 10 s fails with `failedToConnect`.
- Entitlements, as on iOS: the API key (manifest `<meta-data>`) decides which radar models
  the app may scan for, connect to and measure with. Calls it doesn't allow throw
  `featureNotAvailable` (3001); entitlements that can't be fetched or verified throw
  `invalidEntitlements` (3002). A key missing or not a UUID makes `configure` throw
  `missingApiKey` (1003). `SDKFeature` and `FeatureType` describe the features.
- Scanned radars report their model (`deviceType`).

### Android-specific

- Kotlin coroutines in place of Swift concurrency: `suspend` functions, `Flow` for
  readings, and `StateFlow` for the session state.
- `configure` takes a `Context`.
- The SDK runs a `connectedDevice` foreground service while a session is active,
  configured with `SmartCoachDeviceConfigurationOptions.notification`.
- `SmartCoachErrorCode.permissionDenied` (4010) when a Bluetooth runtime permission is
  missing.
- `SmartCoachRadar.name`: the name the radar advertises, matching the number it shows
  while pairing.
- `SmartCoach.measurementStream()`: readings in whatever mode the radar is in, without
  sending it a command.
- `SmartCoachDeviceConfigurationOptions.logger` routes SDK logs to your own logger.

- Entitlements fetched online stay usable offline for about 21 days, including after the
  app restarts; iOS currently needs network access again after a restart.
- If the entitlements service can't be reached (no response, a server error or rate
  limiting) while the phone is online, the SDK falls back to the last entitlements fetched;
  iOS fails with `invalidEntitlements`.

### Known limitations

- SmartCoach 2 readings report direction `unknown`, velocity type `generic`, and no tilt.

### Requirements

Android 10 (API 29)+, `compileSdk` 36+, Kotlin 2.1+, Android Gradle Plugin 8.0+.
