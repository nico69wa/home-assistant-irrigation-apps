# Irrigation Control Home Assistant app

This app serves the irrigation interface through Home Assistant ingress. Home Assistant handles user authentication; the app only accepts requests forwarded by the Supervisor.

On a phone, the schedule shows one day at a time with a run list and Gantt. Tap a run to edit it. Backup and Restore remain available on larger screens.

On the manual watering page, **Next zone** ends the current station early and starts the next queued station. **Stop manual watering** cancels the remaining queue and returns to the schedule.

The manual page refreshes its server state every 15 seconds when idle and every second during manual watering or a pump pause, and reconnects when it becomes visible or the device comes online. Backgrounded browsers may suspend network activity; it refreshes again when reopened. Unlinked stations appear unavailable rather than being hidden.

Use **Admin → Saved blocks** to build and visualise continuous sequences with optional parallel station pairs. The editor uses the schedule's flow and duration rules, without gaps between groups. Opening an older block removes its fixed group times in the editing draft; saving the block does not change existing schedules. The Admin page is organisational and does not add a separate access restriction.

## Data storage

The app stores shared schedules, station configuration, saved watering blocks, configuration and revision history, simulator runtime, and Relayset 1 manual-control runtime in `/data/irrigation.sqlite`. The Supervisor keeps `/data` across app updates and includes it in Home Assistant backups. The simulator runs in the app service, not in the browser, and restores its saved state after an app restart.

Use the **Backup** button in the app to download a portable JSON backup of schedules and settings. **Restore** explicitly replaces that shared configuration and records the pre-restore state in revision history. The SQLite runtime is included in Home Assistant app backups; keep those as the recovery path for live simulator and Relayset 1 state.

On first launch, initialize the repository from the browser that has the current schedules, or restore a JSON backup. Other devices then load the shared Home Assistant data. Existing browser storage is left untouched during migration.

## Watering history

The **Admin → History** tab records observed scheduled and manual runs, filter backwash and bore pump commands. Start times and total watering time are approximate app observations, not measured water flow. Paused and resumed watering is combined, and only deliberately parallel stations are listed as parallel; routine valve handovers are excluded. Earlier runs cannot be reconstructed. After an unexpected restart, incomplete durations are marked as uncertain.

Filter by station to view its recorded runs, including older records for removed stations. **Export for Excel** downloads all matching records as a CSV file, including records not yet shown on screen. Select **All stations and pump events** to export everything. Timestamps in the export are UTC, and each row includes the configured time zone.

History is stored in `/data/irrigation.sqlite.history.sqlite` and is included in Home Assistant app backups. Portable JSON backups and the app's automatic configuration database snapshots do not include history.

## Scope and safety

## Relayset hardware controls

The app uses the Home Assistant Supervisor API to operate Relaysets 1–3 and enabled additional controllers, with Relayset 1 relay 1 as the shared pump. Scheduled runs for mapped stations execute against their relay entities using Home Assistant's configured time zone. Unmapped stations are not operated. If a remote zone stops reporting on while watering, the pump is stopped and a fault is shown. Relaysets 1 and 2 have been commissioned; verify Relayset 2 fail-off behavior independently. Relayset 3 is for bench testing only; its fail-off behavior has not been physically tested. Manual watering is server-owned, persisted in SQLite, and pauses active scheduled runs; paused run time resumes after manual watering ends. Only one manual request can run at a time, with a 240-minute maximum per station per request.

Add controller 4 or another controller under **Admin → Station table → Additional controllers**. The controller starts planning-only. After adoption in Home Assistant, enter the exact switch entity ID for each used output, verify the wiring and fail-off behavior, then enable and save hardware control. Scheduled runs may start immediately after enabling; unavailable relays can cause a hardware fault. Stop watering before changing additional controller settings or station assignments.

Under **Admin → Station table**, edit each independently supplied station and set **Pump required** to No. New and existing stations default to Yes. Stop watering and clear any hardware fault before changing this setting. A no-pump station can run alongside a pump-required station; the pump runs while the latter needs it. Filter backwash and the bore pushbutton always run the pump and pause watering. Verify the independent water supply and Relayset 3 fail-off behavior before using no-pump stations. Displayed pump demand is not confirmation of the physical pump state.

For an unlinked station on Relaysets 1–3, save its controller and output in **Admin → Station table**, then choose **Link relay** and confirm the exact wiring. Relayset 1 output 1 is reserved for the pump; each built-in relayset has eight outputs. Stop watering and clear faults before linking. Linking also enables scheduled runs for that station, which may start immediately. Verify the relay wiring and fail-off behavior before linking.

A pump-required zone is turned on before the shared pump relay. While pump-required watering runs, the app checks that the pump relay is still on and switches it on again if it is off, provided the watering zones are confirmed open; otherwise it stops with a fault. Use the emergency stop, not the relay alone, to stop watering. Shutdown turns the pump off before closing the last pump-required zone. Startup recovery attempts to stop a persisted run. Relayset 1 relay outputs are reported as physically tested to default OFF on startup/reset and Home Assistant/network loss. Independent pump dry-run and overload protection are reported as installed and physically tested. In an emergency, physically isolate the bore pump at its local disconnect; browser controls are not the sole means of pump isolation. Verify additional relaysets' fail-off operation before connecting loads.

The app waits at least three seconds after a station's switch-on confirmation before switching on another station, including across manual handovers. Parallel watering remains available; scheduled finish times stay unchanged, so delayed starts receive less water. If the pump was off, it starts after all starting zones are confirmed, so both zones can water for less time. After an app restart the first station may also wait three seconds. Commands issued outside this app are not covered, and this software delay does not replace checking the electrical supply.

Each relay switch service call and its state confirmation share a 30-second deadline. Other monitoring and shutdown fault handling remain active. A stop request can wait for an in-progress command or station-start delay; physically isolate the pump in an emergency.

Stations assigned to a relayset are shown with it in brackets: **(2-4)** is relayset 2, output 4. The suffix follows the assignment and is not part of the stored station name.

## Relayset 1 inputs

- **Input 1, filter backwash (held contact):** while on, all zones close and the pump runs, even if nothing was watering. Afterwards, interrupted watering finishes its remaining time and connected runs move back; gaps in the schedule absorb the delay. After 45 minutes, or if the input becomes unavailable during a backwash, the pump stops and nothing waters until the input reads off. Press **Retry shutdown** or **Stop** to clear the fault. Only the emergency stop ends a backwash early.
- **Input 2, bore pushbutton:** runs the pump with all zones closed, for water through a manual valve. Set the duration in **Admin → Settings** to 1–600 seconds (default 300). Changes affect the next press, not an active run. Watering is delayed the same way. The button does nothing during a backwash, an emergency stop or a fault. **Stop watering** ends the run early.

## Releases

The Home Assistant app image is built for Home Assistant Green (`aarch64`) and `amd64`. The GitHub Actions workflow publishes versioned images for `v*` tags. The GHCR package must be public for Home Assistant to pull it.
