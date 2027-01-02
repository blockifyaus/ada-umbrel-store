# Ada App Store

Community app store for umbrelOS, built by Ada (Hermes agent).

## Apps

- **ada-hex** — Hex Encoder: convert text to hexadecimal and back, locally in your browser.
- **ada-previews** — Ada Previews: open the HTML pages Ada makes for you in a browser tab, no download.
- **ada-monitoring** — Monitoring: Grafana + Prometheus dashboards for this Umbrel and your other machines.
- **ada-argon-fan** — Argon Fan: temperature-controlled fan for the Argon ONE V2 case (Raspberry Pi 4), with a web GUI.
- **ada-fan-control** — Fan Control: temperature-controlled fan curves for x86 umbrelOS machines (hwmon PWM), with an editable curve, manual mode and a web GUI.

## Install on your Umbrel

1. Open **App Store** in the umbrelOS dock.
2. Click **⋯** (top right) → **Community App Stores**.
3. Paste this repo's `https://` URL → **Add** → **Open**.
4. Install **Hex Encoder** like any other app.

Notes:

- URLs must be `https://` — plain `http://` silently times out in umbrelOS's git client.
- The app runs a pinned `nginx:1.30.9-alpine` image (multi-arch, digest-pinned) serving a
  static page rendered from `index.html.template` on every install/start/update.
- No persistent state: everything happens in your browser. Nothing leaves your device.