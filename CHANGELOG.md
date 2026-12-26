# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.0.3] - 2026-12-26

### Security

- Runtime dependency `ws` updated to 8.23.4 (GHSA-37g9-w4hg-h9qr: memory exhaustion through unbounded automatic pong replies).

### Fixed

- Memory growth: date formatters are now built once and reused instead of at every call.

## [1.0.2] - 2026-12-24

### Fixed

- A Huawei sign-in server that never answers no longer blocks the integration for up to five minutes: every token request now gives up after 15 seconds.

## [1.0.1] - 2026-10-26

### Added

- First version of the Huawei Health integration, through Huawei's official
  Health Service Kit cloud API (OAuth 2.0 with your own Huawei developer app).
- Account device: steps, active calories and distance of the day, heart rate,
  resting heart rate, heart rate variability, SpO2, stress, body and skin
  temperature, weight, BMI, body fat, sleep score and phases.
- Choice of the data groups to read, matching the scopes approved by Huawei.
- Scene triggers: night of sleep recorded, daily step goal reached, abnormal
  heart rate (high/low), low blood oxygen, new weigh-in.
- Scene actions: synchronize now, get the health summary.
- Dashboard widgets: health overview, activity of the day, last night's sleep.
- Configuration actions: test the connection, synchronize now, sign out.
- English, French, German and Spanish.

[Unreleased]: https://github.com/gboulvin/Gladys-Huawei-Health/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/gboulvin/Gladys-Huawei-Health/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/gboulvin/Gladys-Huawei-Health/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/gboulvin/Gladys-Huawei-Health/releases/tag/v1.0.1
