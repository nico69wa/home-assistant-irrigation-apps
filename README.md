# Home Assistant Irrigation Control

This public Home Assistant app repository contains the app manifest and documentation only. The application source remains in the private [home-assistant-irrigation](https://github.com/nico69wa/home-assistant-irrigation) repository; Home Assistant downloads the published image from GHCR.

## Install

1. In Home Assistant, open **Settings > Apps > Install app > menu > Repositories**.
2. Add `https://github.com/nico69wa/home-assistant-irrigation-apps` and return to the app store.
3. Install **Irrigation Control**, then open it through its Home Assistant ingress panel.

The manifest pins version `0.1.0`. The GHCR image is public; no registry credentials are required. The app requires Home Assistant 2026.12 or later and is configured for Home Assistant Green (`aarch64`).

## Data and safety

Shared schedules, stations, saved blocks, configuration history, and simulator runtime are stored in the app's persistent `/data/irrigation.sqlite` and included in Home Assistant backups. The app also supports portable JSON backup and restore for schedules and settings.

This release provides scheduling and offline simulation only. It does not operate physical valves or pumps. Keep existing B-hyve controllers in service until hardware integration and independent safety protections have been implemented and verified.
