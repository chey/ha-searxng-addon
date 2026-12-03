# SearXNG Home Assistant app

Run a **free, privacy-friendly search engine** on your Home Assistant OS device.

This app installs [SearXNG](https://github.com/searxng/searxng), a metasearch engine that respects your privacy and does not track you. It is perfect for integrating **free web search** into your smart home via [OpenClaw](https://github.com/OpenClaw).

> [!NOTE]
> **Apps, not add-ons.** Since Home Assistant 2026.2, add-ons are called **apps**, and the Add-on Store is the **app store**. They are the same thing. If you are still on an older release, the old menu names are given in brackets below.

Apps only exist on **Home Assistant OS** (or the legacy Supervised install). On a Container install there is nothing to add.

## Installation

### One click

[![Open your Home Assistant instance and show the add app repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fchey%2Fha-searxng-addon)

### Manual

1. Open Home Assistant.
2. Go to **Settings** → **Apps** → **Install app** *(older UI: Settings → Add-ons → Add-on Store)*.
3. In the top-right corner, select **Menu** → **Repositories** *(older UI: the three-dot menu → Repositories)*.
4. In the **Add repository** dialog, enter the URL under **URL** and select **Add**:

   ```text
   https://github.com/chey/ha-searxng-addon
   ```

   A `#branch` suffix is allowed (`...ha-searxng-addon#next`) — that is how you would offer a beta channel.
5. Your apps now appear in the app store, under the repository name **SearXNG Home Assistant apps**. Select the **SearXNG** app.
6. On the **Configuration** tab, set any settings the app needs (see [the app's documentation](searxng/DOCS.md#configuration)), then select **Save**.
7. On the **Info** tab, select **Install**, then **Start**.

To look for new versions of the apps, select **Menu** → **Check for updates** in the app store.

## Usage

### Open the web interface

On the app page (**Settings** → **Apps** → **SearXNG**), select **Open Web UI** on the **Info** tab.

Or open the address directly:

```text
http://homeassistant.local:8888
```

or:

```text
http://HOME_ASSISTANT_IP:8888
```

`homeassistant.local` only resolves on clients that support mDNS (for example, macOS). Elsewhere, use the IP shown in **Settings** → **System** → **Information** (Network column).

`8888` is the default **host** port for container port `8080/tcp`. You can change it — or clear the field to turn it off — on the **Configuration** tab, under **Network** *(older UI: the "Network" section of the add-on config)*. Then restart the app and use the new port.

### Test JSON output (for OpenClaw)

```bash
curl "http://homeassistant.local:8888/search?q=test&format=json"
```

Keep the URL in quotes: an unquoted `&` backgrounds the command in your shell and you get no results.

If you see JSON search results, the app is ready for OpenClaw.

## OpenClaw integration

Configure OpenClaw to use SearXNG with:

```yaml
searxng:
  baseUrl: http://homeassistant.local:8888
```

or:

```yaml
searxng:
  baseUrl: http://HOME_ASSISTANT_IP:8888
```

OpenClaw connects from outside Home Assistant, so the host port must stay enabled and must match `baseUrl`. (The authenticated ingress path used by other apps is not usable for external tools.)

## Troubleshooting

The repository was added, but the app is missing from the app store:

1. Refresh your browser.
2. Make sure the repository actually contains an app (integrations, dashboard cards and themes go to the Marketplace instead).
3. If it is still missing, some configuration data is invalid: open **Settings** → **System** → **Logs**, then in the top-right corner select the button showing **Home Assistant Core** and choose **Supervisor**.
4. Report the problem to the maintainer of this repository.

The app's slug in the app store, in logs and in system metrics is prefixed with the repository ID — the first 8 characters of the SHA-1 hash of the repository URL, so `019eeec2_searxng` for the URL above. Keep the URL stable: a renamed repository or a different branch is a different app to Home Assistant.

## Notes

This app is built on the official SearXNG Docker image.

The first version runs SearXNG as a single container without Valkey/Redis.

Because there is no Valkey container in this app, the SearXNG limiter is disabled.

This is suitable for private LAN use.

## Repository layout

```text
ha-searxng-addon/
├── repository.yaml   # repository name, URL, maintainer
├── README.md
├── LICENSE
└── searxng/
    ├── config.yaml   # app manifest read by the Supervisor
    ├── Dockerfile
    ├── run.sh
    ├── README.md     # intro shown in the app store
    ├── DOCS.md       # the Documentation tab of the app
    └── CHANGELOG.md  # shown when an update is available
```

Optional files the Supervisor also picks up: `icon.png`, `logo.png`, `apparmor.txt`, `translations/en.yaml`.
