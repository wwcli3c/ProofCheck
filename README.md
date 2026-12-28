<p align="center"><img src="docs/images/banner.svg" width="100%" alt="ProofCheck. Device inspection and repair records that say where every result came from."></p>

A tool for inspecting devices and documenting repairs. ProofCheck guides someone through testing a phone or computer, records what was found and how it was found, and produces a report that can be shared through a private, expiring link.

The interface is in Arabic. Arabic documentation: [overview](docs/ar/README.md) · [deployment guide](docs/ar/deployment-guide.md) · [feature matrix](docs/ar/feature-matrix.md)

<p align="center">
  <a href="#demo"><img src="docs/images/nav/demo.svg" width="32%" alt="Demo: See an inspection"></a>
  <a href="#architecture"><img src="docs/images/nav/architecture.svg" width="32%" alt="Architecture: Two modes, one server"></a>
  <a href="#getting-started"><img src="docs/images/nav/run-it.svg" width="32%" alt="Run it: No packages to install"></a>
</p>

<p align="center"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&amp;logoColor=white&amp;style=for-the-badge" alt="Python 3.10+"> <img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&amp;logoColor=white&amp;style=for-the-badge" alt="SQLite"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&amp;logoColor=black&amp;style=for-the-badge" alt="JavaScript"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&amp;logoColor=white&amp;style=for-the-badge" alt="Docker"></p>

## Demo

<p align="center"><img src="docs/images/demo.gif" width="100%" alt="ProofCheck running in the browser: device checks, then CPU, memory and storage benchmarks"></p>

<sub>Recorded from the app running on a local server.</sub>

## The problem

Buying or repairing a used device relies on trust. A seller says the battery was replaced or the screen is original, and there is rarely a record to check. Many inspection tools make this worse by reporting a simple "pass" without saying what was measured.

ProofCheck labels every result with its source: measured on this computer, measured in the browser, reported by the operating system, confirmed by the user, or unavailable. A pass means that the described test completed. It does not certify that a part is genuine.

## Features

<table>
<tr>
<td width="50%" valign="top">

**Interactive checks**<br>
Screen, touch, camera, microphone, speakers and keyboard.

</td>
<td width="50%" valign="top">

**Browser benchmarks**<br>
CPU, memory and IndexedDB storage, run on the visitor's own device.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Local hardware inspection**<br>
Desktop mode reads the data the operating system exposes.

</td>
<td width="50%" valign="top">

**Repair log and evidence**<br>
PNG, JPEG, WebP and PDF attachments, each stored with a SHA-256 hash.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Shareable reports**<br>
Expire after 1 to 30 days, can be revoked, and hide the serial number and seller.

</td>
<td width="50%" valign="top">

**Installable web app**<br>
Includes a manifest and a service worker.

</td>
</tr>
</table>

## Architecture

```mermaid
flowchart LR
    B["Browser app<br/>checks and benchmarks"] -->|JSON API| S["Python HTTP server<br/>standard library only"]
    S --> D[("SQLite<br/>sessions, evidence, shares")]
    S -->|desktop mode only| H["Local hardware inspector"]
    B -->|expiring token| R["Redacted report"]
    R --> S
```

The server runs in one of two modes:

| Mode | Listens on | Hardware inspection |
|---|---|---|
| `desktop` | localhost only | Yes, for the computer it runs on |
| `web` | All interfaces, meant for use behind HTTPS | Blocked; checks run in the visitor's browser |

### Security decisions

- Session and share tokens come from Python's `secrets` module
- A strict Content Security Policy, and cross-origin requests are rejected
- Uploads are identified by file signature rather than extension, and limited to 2 MiB each and 30 per session
- Write requests are rate limited in web mode
- Clients cannot overwrite results that the server measured itself

## Getting started

The server needs Python 3.10 or later and no third-party packages.

```bash
git clone https://github.com/wwcli3c/ProofCheck.git
cd ProofCheck

# Inspect this computer
python server.py

# Or run the browser-only version
python server.py --mode web --port 8765 --no-browser
```

Then open <http://127.0.0.1:8765>.

To host it with automatic HTTPS, copy `.env.example` to `.env`, set your domain, and run `docker compose up -d`. The setup uses Caddy as a reverse proxy. `render.yaml` describes a deployment on Render.

## Tests

```bash
python -m unittest discover -s tests -v
```

Nine API tests cover session isolation, evidence upload, report redaction and revocation, input validation, cross-origin blocking, rate limiting and the separation between modes.

## Project structure

```text
server.py          HTTP server, API and database
legacy_agent.py    Operating system hardware queries
index.html         Application page
assets/            Frontend code, benchmark worker, styles and icons
tests/             API tests
tools/             Database backup and browser smoke test
docs/ar/           Arabic documentation
docs/images/       Images used in this page
```

## Limitations

- Browsers reveal little about hardware, so web mode cannot read details such as SMART data
- No software check can prove that a part is original
- The automated tests cover the API. The app has not been validated across a range of physical devices

## Next steps

- Add an English interface
- Run the tests automatically with GitHub Actions
- Test on a documented set of real phones and laptops
