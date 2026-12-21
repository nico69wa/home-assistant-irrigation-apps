# Irrigation Control

Irrigation Control serves the shared irrigation interface through Home Assistant ingress. Home Assistant handles user authentication; the app accepts requests forwarded by the Supervisor.

## Shared data and backups

Schedules, stations, saved watering blocks, configuration and revision history, simulator runtime, and Relayset 1 manual-control runtime are stored in `/data/irrigation.sqlite`. Home Assistant preserves `/data` across app updates and includes it in app backups.

Use the app's **Backup** button to download a portable JSON backup of schedules and settings. **Restore** replaces shared configuration and records the pre-restore state in revision history. The SQLite database in Home Assistant backups is the recovery path for simulator and Relayset 1 runtime.

On first launch, initialize from the browser that has the current schedules, or restore a JSON backup. Other devices then use the shared Home Assistant data. Existing browser storage is left untouched during migration.

## Relayset 1 bench controls

The app has a separate manual-control panel for Relayset 1. It uses the Home Assistant Supervisor API and only accepts stations explicitly mapped to Relayset 1 and marked `bench-no-loads`. Simulator operation does not issue hardware commands. The zone relay is turned on before the shared pump relay; stopping turns the pump off before the zone. Only one zone can run at a time, and each request is limited to 240 minutes per station. The active runtime is persisted and startup recovery attempts to turn off the pump and zone.

Bench/no-load use only: do not connect pump or valve loads or use this panel for irrigation until independent fail-off protection and all required hardware interlocks have been verified. A server timer cannot protect against app, host, or network failure. Keep the existing B-hyve controllers in service. Relaysets 2–4 are planned and are not operable.

## Releases

This release adds bench-only Relayset 1 manual control; real irrigation operation remains unverified and unsupported.
