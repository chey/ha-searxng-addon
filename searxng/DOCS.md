# SearXNG

Run SearXNG as a Home Assistant app (add-ons were renamed apps in Home Assistant 2026.2 — the term "add-on" still appears in the Supervisor logs and API).

## Configuration

Open the **Configuration** tab of the app page (**Settings** → **Apps** → **SearXNG**), change a field and select **Save**. Restart the app if it is running, then the new values apply.

```yaml
secret_key: ""
```

If `secret_key` is empty, the app generates a temporary key at startup. Sessions, and SearXNG's own preferences, then break every time the app restarts.

For stable sessions, configure a persistent secret key. You can generate one with:

```bash
openssl rand -hex 32
```

### Network

Under **Network** on the same tab, container port `8080/tcp` is mapped to host port `8888` by default.

- Change the number to move the web UI to another port.
- Clear the field to close the port (use **Show disabled ports** to see it again).
- Select **Reset to defaults** to get `8888` back.

Any external client — OpenClaw, a browser on your LAN, the `curl` test — needs this port open and has to use the port you configured.

## SearXNG settings

The app starts the official SearXNG image and rewrites its `settings.yml` at every start, using SearXNG's own settings path (`__SEARXNG_SETTINGS_PATH`, `/etc/searxng/settings.yml` in the image), with:

```yaml
use_default_settings: true

search:
  formats:
    - html
    - json

server:
  bind_address: "0.0.0.0"
  port: 8080
  limiter: false
  image_proxy: true
```

JSON output is enabled for OpenClaw compatibility.

The file is generated inside the container at each start — do not edit it there and do not expect those edits to survive a restart or an update. Configure the app through the options above instead; the app's public config folder (`/config`, the Supervisor's `app_config` folder) is mounted read/write for future use.

## OpenClaw

Use this base URL:

```yaml
searxng:
  baseUrl: http://homeassistant.local:8888
```

Check it from a shell (quote the URL, otherwise `&` backgrounds the command):

```bash
curl "http://homeassistant.local:8888/search?q=test&format=json"
```

## Notes

No Valkey/Redis container is included, so the SearXNG limiter is disabled. This is fine for private LAN use; add a Valkey app and enable the limiter if you ever expose this engine more widely.
