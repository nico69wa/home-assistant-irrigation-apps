# Irrigation Control

Irrigation Control serves the shared irrigation interface through Home Assistant ingress. Home Assistant handles user authentication; the app accepts requests forwarded by the Supervisor.

## Shared data and backups

Schedules, stations, saved watering blocks, configuration and revision history, and simulator runtime are stored in `/data/irrigation.sqlite`. Home Assistant preserves `/data` across app updates and includes it in app backups.

Use the app's **Backup** button to download a portable JSON backup of schedules and settings. **Restore** replaces shared configuration and records the pre-restore state in revision history. The SQLite database in Home Assistant backups is the recovery path for simulator runtime.

On first launch, initialize from the browser that has the current schedules, or restore a JSON backup. Other devices then use the shared Home Assistant data. Existing browser storage is left untouched during migration.

## Scope and safety

This release provides schedules, station data, and offline simulation only. It does not communicate with ESPHome or operate physical irrigation outputs. Keep existing B-hyve controllers in service until hardware control and independent safety protections are implemented and verified.
