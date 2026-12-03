# Changelog

## 1.1.0

- Manifest modernised for the current Supervisor schema: `map` entries now use
  `type: app_config` with `read_only: false` instead of the deprecated
  `addon_config:rw` short form (the old name logs a deprecation warning).
- Documentation rewritten for Home Assistant 2026.2+, where add-ons are called
  **apps**: new install path (Settings → Apps → Install app), app store, **Open Web UI**,
  and the **Configuration**/**Info** tabs used to set options and ports.
- Added a one-click `my.home-assistant.io` link and app-store troubleshooting steps.
- Quoted the `curl` example so the `&format=json` parameter is not eaten by the shell.

## 1.0.5

- SearXNG app with JSON output enabled for OpenClaw.
