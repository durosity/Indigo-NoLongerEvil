# Changelog

Versions use the Indigo Plugin Store format (8 characters max, e.g. 1.00.0) from 1.00.0
onwards. Releases 2026.11.29.001 and 2026.12.01.001 used a date format.

## 1.00.0
- Renumbered for the Indigo Plugin Store, which accepts version numbers of up to 8
  characters. The code is the same as 2026.12.01.001.

## 2026.12.01.001
- Fix: "event stream lost (ConnectionError); retry in 2s" warnings every 10 minutes on
  self-hosted and embedded connections. When the server has nothing to report for 10
  minutes, the plugin reconnects the event stream. `requests` reports that idle timeout
  as a ConnectionError rather than a ReadTimeout, so it was logged as a failure. It's now
  a silent reconnect (debug log only). Real connection failures still warn and back off.

## 2026.11.29.001
- °C / °F per thermostat device: same as the thermostat's display (default), Celsius or
  Fahrenheit. Converts all temperature states, setpoints and the eco temperature and
  range actions. °F setpoints step in whole degrees. New `temperatureUnit` state. (#2)
- Temperature commands are refused, not guessed, until a thermostat set to follow its
  display has reported its unit
- Fix: "state key setpointHeat not defined" errors. A thermostat not wired to heating
  reports `can_heat: false`, which removed the heat setpoint. It now always stays.
- Fix: thermostats without a Heat Link were shown as having hot water control and asked
  for a capture. `has_hot_water_control` is now trusted, and four more fields seen on a
  real Gen 2 are recognised.
- Simulator: `--fahrenheit` and `--unwired` modes

## 0.2.0
- Hot water / Heat Link states (experimental, from the NLE protocol docs): control detected,
  mode, boost active and end time, temperature, eco behaviour, raw fields reported
- Boost Hot Water action (experimental; self-hosted and embedded)
- Heat Link / hot water capture: records raw buckets and a change timeline while you use the
  hot water controls, with markers, then saves a redacted report and opens a pre-filled
  GitHub issue
- Self-hosted connections can read the server's database file for raw buckets
  (hot water states, captures, diagnostics)
- The plugin asks for a capture when hot water control, or an undocumented hot water field,
  is first seen
- `time_to_target` now treated as seconds remaining (per NLE docs); epoch values still work
- Simulator: `--heat-link` mode. Mock cloud API: hot water fields
- GitHub issue templates (Heat Link capture, bug report)

## 0.1.0
- First prototype: self-hosted, embedded and nolongerevil.com connections; native Indigo
  thermostat devices; eco, eco temperatures, range, fan timer; diagnostics; simulator and
  mock cloud API
