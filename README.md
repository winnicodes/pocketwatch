<div align="center">

<a href="https://winnicodes.github.io/pocketwatch/"><img src="docs/hero.png" alt="pocketwatch: time tracking made simple. The running timer and the history on the desktop, the history on a phone"></a>

# pocketwatch

Minimal time tracking.<br>
Start the timer with one click. Send the PDF to the client. All data stays on your machine.

**[Live demo](https://winnicodes.github.io/pocketwatch/)** · [Features](#features) · [Installation](#installation) · [Development](docs/dev.md)

![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white) ![Self-hosted](https://img.shields.io/badge/self--hosted-yes-f5c065?style=flat-square) ![License MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

## Why pocketwatch?

- **Your data stays yours.** Two JSON files on your disk. No account, no subscription, no tracking, no cloud.
- **Fast.** No database, no loading spinner. Start and stop are one click.
- **Ready to invoice.** PDF report with your name on it, or CSV for your spreadsheet.
- **One container.** `docker compose up -d` – runs on a NAS or a laptop.

> [!TIP]
> The [live demo](https://winnicodes.github.io/pocketwatch/) is a single HTML file with the full app and demo data. Nothing is saved; a reload starts it again.

## Features

| Feature | What it does |
|:-:|---|
| <img src="docs/icons/track.svg" width="24" height="24" alt=""><br>**Track** | Timer to the second that continues after a reload. Client list with the most recent first. Edit the activity while the timer runs. Totals for today and this week, and a notice after 8 hours. |
| <img src="docs/icons/history.svg" width="24" height="24" alt=""><br>**History** | Search client and activity. Entries are grouped by day, with the total of the selection in the footer. |
| <img src="docs/icons/period.svg" width="24" height="24" alt=""><br>**Period** | Day, Week, Month or Year, with arrows to step back and forth. **All** shows the full history. |
| <img src="docs/icons/edit.svg" width="24" height="24" alt=""><br>**Edit** | Change start and end with date and time; the duration updates immediately. An end before the start is rejected, and delete asks first. |
| <img src="docs/icons/export.svg" width="24" height="24" alt=""><br>**Export** | PDF with your name and page numbers, or CSV (semicolons, BOM for Excel). Export the current view, a standard period or a date range, optionally times only. |
| <img src="docs/icons/settings.svg" width="24" height="24" alt=""><br>**Settings** | Name for the PDF, German or English, 12 or 24 hours, sticky day heading, long-timer reminder. Round times to 1–60 minutes. |
| <img src="docs/icons/devices.svg" width="24" height="24" alt=""><br>**Desktop and phone** | Two columns on a large screen, one view at a time on a phone. With “Add to Home Screen” it opens without a browser bar. |
| <img src="docs/icons/privacy.svg" width="24" height="24" alt=""><br>**Private** | No analytics, no external fonts, no external API. pocketwatch loads nothing from outside. |

## Screenshots

<a href="docs/gallery-responsive.png"><img src="docs/gallery-responsive.png" alt="Desktop and phone: two columns on a big screen, one view at a time on a phone"></a>

<a href="docs/gallery-export.png"><img src="docs/gallery-export.png" alt="Export: the PDF and CSV dialog on the desktop and on a phone"></a>

<details>
<summary><h3>Show more: Edit and Settings</h3></summary>
<br>

<a href="docs/gallery-edit.png"><img src="docs/gallery-edit.png" alt="Edit: the Edit Entry dialog on the desktop and on a phone"></a>

<a href="docs/gallery-settings.png"><img src="docs/gallery-settings.png" alt="Settings: name for the PDF, language, time format and rounding"></a>

</details>

## Installation

The image is on the GitHub Container Registry. It is built for `linux/amd64`. No build, no Node.js on the host.

### Docker

```bash
docker run -d --name pocketwatch -p 8080:80 \
  -v "$(pwd)/data:/var/www/html/data" \
  ghcr.io/winnicodes/pocketwatch:latest
```

Open <http://localhost:8080>.

### Docker Compose

Put [docker-compose.yaml](docker-compose.yaml) in an empty folder and run:

```bash
docker compose up -d
```

To update:

```bash
docker compose pull && docker compose up -d
```

Pin a version tag (e.g. `ghcr.io/winnicodes/pocketwatch:1.2.0`) if you want to control when you update.

### Unraid

pocketwatch is in **Community Applications**: *Apps* → search `pocketwatch` → *Install*. The defaults are correct:

| Setting | Default |
|---|---|
| WebUI | `8080` (host) → `80` (container) |
| Data | `/mnt/user/appdata/pocketwatch` → `/var/www/html/data` |

Update via *Docker → Check for Updates → Apply*. PUID/PGID are not needed; the container fixes the owner of the appdata folder at start.

Without Community Applications: *Docker → Add Container* with repository `ghcr.io/winnicodes/pocketwatch:latest` and the port and path above.

## Data and privacy

All data lives in the mounted `data/` folder:

<img src="docs/icons/track.svg" width="20" height="20" align="absmiddle" alt="">&nbsp; `times.json` – the time entries

<img src="docs/icons/settings.svg" width="20" height="20" align="absmiddle" alt="">&nbsp; `config.json` – the settings

Writes go to a temporary file that is then renamed, so an interrupted write cannot damage your data. To back up, copy the folder.

pocketwatch sends nothing and loads nothing from outside: no analytics, no external fonts, no external API.

> [!WARNING]
> The API has **no authentication**. Run pocketwatch in your own LAN only. Anyone who can open the URL can read and change all entries. For outside access, use a reverse proxy with authentication or a VPN.

## Upcoming features

<img src="docs/icons/clients.svg" width="20" height="20" align="absmiddle" alt="">&nbsp; Desktop client and Android app

<img src="docs/icons/themes.svg" width="20" height="20" align="absmiddle" alt="">&nbsp; Themes

<img src="docs/icons/profiles.svg" width="20" height="20" align="absmiddle" alt="">&nbsp; Multiple profiles

## Development

Architecture, build, project layout, tech stack and release: see [docs/dev.md](docs/dev.md).

## Support

<img src="docs/icons/issues.svg" width="20" height="20" align="absmiddle" alt="">&nbsp; Problems and feature requests: [GitHub Issues](../../issues).

<img src="docs/icons/coffee.svg" width="20" height="20" align="absmiddle" alt="">&nbsp; If pocketwatch saves you time, you can [buy me a coffee on Ko-fi](https://ko-fi.com/winnicodes).

## License

[MIT](LICENSE)
