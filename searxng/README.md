# SearXNG

Private SearXNG metasearch engine for OpenClaw.

Runs the official SearXNG image as a Home Assistant **app** (formerly known as an add-on), listening on container port `8080/tcp`, published on host port `8888` by default. JSON output is enabled so tools such as OpenClaw can read the results.

- Open **Open Web UI** on the app page, or browse `http://homeassistant.local:8888`.
- Set `secret_key` on the **Configuration** tab — see the **Documentation** tab for details.

Requirements: Home Assistant OS (or a Supervised install).
