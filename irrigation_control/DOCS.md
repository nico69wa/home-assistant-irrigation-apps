# Irrigation Control Home Assistant app

This app serves the irrigation interface through Home Assistant ingress. Home Assistant handles user authentication; the app only accepts requests forwarded by the Supervisor.

On a phone, the schedule shows one day at a time with a run list and Gantt. Tap a run to edit it. Backup and Restore remain available on larger screens.

## Data storage

The app stores shared schedules, station configuration, saved watering blocks, configuration and revision history, simulator runtime, and Relayset 1 manual-control runtime in `/data/irrigation.sqlite`. The Supervisor keeps `/data` across app updates and includes it in Home Assistant backups. The simulator runs in the app service, not in the browser, and restores its saved state after an app restart.

Use the **Backup** button in the app to download a portable JSON backup of schedules and settings. **Restore** explicitly replaces that shared configuration and records the pre-restore state in revision history. The SQLite runtime is included in Home Assistant app backups; keep those as the recovery path for live simulator and Relayset 1 state.

On first launch, initialize the repository from the browser that has the current schedules, or restore a JSON backup. Other devices then load the shared Home Assistant data. Existing browser storage is left untouched during migration.

## Scope and safety

## Relayset hardware controls

The app uses the Home Assistant Supervisor API to operate Relaysets 1–3 and enabled additional controllers, with Relayset 1 relay 1 as the shared pump. Scheduled runs for mapped stations execute against their relay entities using Home Assistant's configured time zone. Unmapped stations are not operated. If a remote zone stops reporting on while watering, the pump is stopped and a fault is shown. Relaysets 1 and 2 have been commissioned; verify Relayset 2 fail-off behavior independently. Relayset 3 is for bench testing only; its fail-off behavior has not been physically tested. Manual watering is server-owned, persisted in SQLite, and pauses active scheduled runs; paused run time resumes after manual watering ends. Only one manual request can run at a time, with a 240-minute maximum per station per request.

Add controller 4 or another controller under **Stations → Additional controllers**. The controller starts planning-only. After adoption in Home Assistant, enter the exact switch entity ID for each used output, verify the wiring and fail-off behavior, then enable and save hardware control. All controllers use the shared pump. Scheduled runs may start immediately after enabling; unavailable relays can cause a hardware fault. Stop watering before changing additional controller settings or station assignments.

The zone relay is turned on before the shared pump relay. Shutdown turns the pump off before closing the zone. Startup recovery attempts to stop a persisted run. Relayset 1 relay outputs are reported as physically tested to default OFF on startup/reset and Home Assistant/network loss. Independent pump dry-run and overload protection are reported as installed and physically tested. In an emergency, physically isolate the bore pump at its local disconnect; browser controls are not the sole means of pump isolation. Verify additional relaysets' fail-off operation before connecting loads.

Stations assigned to a relayset are shown with it in brackets: **(2-4)** is relayset 2, output 4. The suffix follows the assignment and is not part of the stored station name.

## Relayset 1 inputs

- **Input 1, filter backwash (held contact):** while on, all zones close and the pump runs, even if nothing was watering. Afterwards, interrupted watering finishes its remaining time and connected runs move back; gaps in the schedule absorb the delay. After 45 minutes, or if the input becomes unavailable during a backwash, the pump stops and nothing waters until the input reads off. Press **Retry shutdown** or **Stop** to clear the fault. Only the emergency stop ends a backwash early.
- **Input 2, bore pushbutton:** runs the pump for 5 minutes with all zones closed, for water through a manual valve. Watering is delayed the same way. The button does nothing during a backwash, an emergency stop or a fault. **Stop watering** ends the run early.

## Releases

The Home Assistant app image is built for Home Assistant Green (`aarch64`) and `amd64`. The GitHub Actions workflow publishes versioned images for `v*` tags. The GHCR package must be public for Home Assistant to pull it.
