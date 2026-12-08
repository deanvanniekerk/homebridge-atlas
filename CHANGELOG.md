# Changelog

Release notes for `homebridge-atlas` live here. The release workflow publishes the section matching `package.json` to GitHub, so the npm package, tag and GitHub release all use the same version and notes.

## [1.0.4] - 2026-12-08

### Fixed

- Use RISCO Cloud's new API address, `https://rcapi.riscocloud.com`. RISCO retires the old `https://www.riscocloud.com/webapi` address on 15 January 2027, after which earlier versions can no longer reach the panel.

## [1.0.3] - 2026-09-22

### Changed

- Organize cloud, site and Homebridge modules so their responsibilities and imports are easier to follow.
- Replace ESLint and Prettier with Biome, move tests beside their TypeScript source files and run them with Vitest.
- Validate configuration and cloud data with Zod while preserving the existing plugin behavior and safe error categories.
- Use `rimraf` and TypeScript for the production build, and add a project structure guide.

## [1.0.2] - 2026-09-16

### Changed

- Host the README screenshots as GitHub assets so they render from an absolute URL without increasing the npm package size.

## [1.0.1] - 2026-09-16

### Changed

- Expand the npm package description and keywords so Atlas Home Security and RISCO Cloud users can find the plugin with product and alarm-system searches.

## [1.0.0] - 2026-09-16

### Added

- First stable release of Atlas Home Security (RISCO Cloud) monitoring for Homebridge: a Security System per partition and a motion or contact sensor per detector, with bypassed detectors shown as inactive and zone trouble shown as a fault.
- Push updates from the RISCO Cloud event stream, reading the cloud's cached state and falling back to polling when the stream is unavailable.
- Settings page that signs in, loads the panel's detectors and sets which appear in Apple Home and their sensor type.
- Optional arming and disarming, off by default: arming is refused while the panel reports it is not ready, commands are refused while the panel is offline, and no command is ever replayed.
- Sanitized diagnostic reports with connection, read and push statistics.

### Known limitations

- Full (Away) arming has not been exercised on real hardware; partial arming, disarming and the not-ready refusal have. See [validation](docs/VALIDATION.md).
- The panel's zone type does not distinguish motion from contact detectors, so sensor types come from detector names or the settings page.

## [0.1.0-alpha.6] - 2026-09-15

### Changed

- When installed without an account, the plugin logs that it is not configured, starts no monitoring and removes accessories from an earlier setup.
- Declare HAP transport support for Homebridge plugin discovery.
- Publish through the same approved GitHub Actions procedure as homebridge-centsys, which creates the matching Git tag and GitHub release from this changelog.
- The development-only `diagnose` tool is no longer included in the npm package.

## [0.1.0-alpha.5] - 2026-09-15

### Fixed

- Partition readiness uses the values observed on a real panel: `readyState` 2 is ready and 0 is not ready. The unobserved 1 is no longer assumed to mean ready.

## [0.1.0-alpha.4] - 2026-09-15

### Added

- Zone faults: a zone's trouble flag sets the sensor's fault status in Apple Home, and the settings page marks faulted detectors.
- Panel offline: when the panel is disconnected from RISCO Cloud, the security system and every zone show a fault, the log warns once, and commands are refused.
- Arming is refused with a log warning while the panel reports the partition is not ready to arm; disarming is never blocked.
- Partition readiness, panel online state and zone fault count in the diagnostic report.

### Fixed

- The security system no longer shows a fault just because state was read from the cloud's cache, which push updates do routinely.
- Refreshes around a push drop and reconnect read the cloud's cached state instead of asking the panel.

## [0.1.0-alpha.3] - 2026-09-15

### Fixed

- A dropped push connection no longer makes accessories briefly unavailable: state stays fresh for one polling window while the plugin refreshes and reconnects.

### Added

- Connection length and silence before a drop in the diagnostic report.

## [0.1.0-alpha.2] - 2026-09-15

### Added

- Push updates (default): listen to the RISCO Cloud event stream and refresh on change, reading the cloud's cached state and asking the panel only when the cache is older. Polling drops to a five-minute safety net while connected and resumes at the configured interval when the stream is unavailable.
- `updates` option (`push` or `poll`) in configuration and the settings page.
- Push connection, update latency and event counts in the diagnostic report.

## [0.1.0-alpha.1] - 2026-09-15

### Added

- Settings page that signs in, loads every detector and lets you choose which appear in Apple Home and whether each is a motion or contact sensor.
- Vendor result codes and read statistics in the log and diagnostic report.

### Fixed

- A live panel read that exceeds the request deadline now falls back to the cloud's cached state instead of backing off until the site goes stale.

## [0.1.0-alpha.0] - 2026-09-15

### Added

- RISCO Cloud mobile API client with three-stage sign-in, bounded retries and PIN-lockout protection.
- One Security System per partition and one motion or contact sensor per zone.
- Optional arming and disarming, off by default, with confirmation polling and no command replay.
- Sanitized debug diagnostics and a read-only `npm run diagnose` account check.
