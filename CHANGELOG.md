# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.2.2] - 2026-12-08

### Changed

- Cover: the official logo of Jeedom (with its trademark notice)

## [0.2.1] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.2.0] - 2026-11-25

### Added

- Pilot wire heaters (Jeedom "Heating pilot wire" commands with order buttons
  such as Eco or Hors gel, e.g. a Qubino Flush Pilot Wire through the Z-Wave JS
  plugin) are offered as a pilot wire mode (off, frost protection, eco,
  comfort -2, comfort -1, comfort) that the Gladys thermostat can drive,
  instead of a switch that only knew comfort and off. Only the orders the
  equipment has a button for are offered, so the thermostat falls back on
  them (off when there is no frost protection button).
- **Action needed for a pilot wire heater already in Gladys as a switch**:
  after this update, the old switch no longer responds nor receives a state
  until you run Discovery again and accept the update of the device. The
  update deletes the switch and its history and adds the pilot wire mode.
  Scenes that used the switch must be redone with the pilot wire mode.

### Changed

- Integration SDK 0.16.1; tests stop after 60 s instead of hanging.

## [0.1.3] - 2026-10-28

### Fixed

- A mode option without a label is labelled with its value, and one whose value
  is blank, padded with spaces or repeated once cut is left out, so one odd
  option can no longer make Gladys refuse the whole publication and leave
  Discovery empty.

## [0.1.2] - 2026-10-16

### Changed

- README: the store install note replaces the work-in-progress notice, and the
  Releasing section no longer says the store topic is still to be added.

### Fixed

- An answer of Jeedom over the size limit (32 MB) is reported as such, instead
  of a truncated answer read as "not a Jeedom API answer".

## [0.1.1] - 2026-10-15

### Added

- Connection to a Jeedom 4 box through its JSON-RPC API (http or https, API key
  of the core or of a user; TLS verification can be turned off for a
  self-signed certificate).
- Every enabled and visible Jeedom equipment offered in Discovery, one Gladys
  device per equipment, named after its room.
- The Jeedom generic types turned into Gladys features: lights (on/off,
  brightness, color, color temperature), plugs and switches (with their power,
  energy and voltage), shutters, gates, locks, sirens, thermostats (setpoint,
  temperatures, heating state, mode list), mode and alarm lists, ~40 sensor
  types, energy meters; the other visible info commands as values or texts.
- The states follow Jeedom within seconds (`event::changes`), the values missed
  while Jeedom was unreachable come back at the reconnection.
- Gladys commands run the Jeedom actions (`cmd::execCmd`).
- Transport badges: unreachable when Jeedom is, or when the "Online" command of
  an equipment says so.
- "Test the connection" button: Jeedom version, equipments, commands and
  devices offered.
- Sensor readings throttled to a configurable interval, all states within the
  Gladys rate limit.

[Unreleased]: https://github.com/LM1LC3N7/gladys-jeedom/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/LM1LC3N7/gladys-jeedom/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/LM1LC3N7/gladys-jeedom/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/LM1LC3N7/gladys-jeedom/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/LM1LC3N7/gladys-jeedom/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-jeedom/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-jeedom/releases/tag/v0.1.1
