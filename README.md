<p align="center">
  <img src="docs/assets/banner.svg" alt="Security Event Logger" width="100%">
</p>

<p align="center">
  <img alt="Python: Flask" src="https://img.shields.io/badge/Python-Flask-000000?logo=flask&logoColor=white">
  <img alt="encryption: Fernet" src="https://img.shields.io/badge/encryption-Fernet-7C3AED">
  <img alt="monitoring: psutil" src="https://img.shields.io/badge/monitoring-psutil-2F855A">
  <img alt="UI: Tailwind + Alpine.js" src="https://img.shields.io/badge/UI-Tailwind%20%2B%20Alpine.js-06B6D4?logo=tailwindcss&logoColor=white">
</p>

<p align="center"><b>A dashboard for logging security events and watching a machine</b><br>
<i>Record events with a severity, search them later, and watch CPU, memory, disk and network in the browser.</i></p>

<p align="center">
  <a href="#quickstart"><b>Quickstart</b></a> |
  <a href="#features"><b>Features</b></a>
</p>

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Features

| Area | What you get |
|---|---|
| **Event log** | Critical, High, Medium and Low events with source, user and time |
| **Search** | Filter by date, severity or text, with pages |
| **Encryption** | Log data is encrypted with a Fernet key |
| **System monitor** | CPU, memory, disk, network speed and running processes |

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## How it works

<p align="center"><img src="docs/assets/flow.svg" alt="Animated diagram of how Security Event Logger works" width="100%"></p>

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Quickstart

```bash
git clone https://github.com/patelhashilkumar/security-event-logger.git
cd security-event-logger
pip install -r requirements.txt flask
python app.py
```

Open **http://localhost:5000**.

The key is read from `ENCRYPTION_KEY` in a `.env` file. Use your own key, and keep `.env` out of Git.

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Repository

```text
app.py                    web app and system monitor
security_logger.py        command-line logger
security_logger_gui.py    desktop (Tkinter) version
templates/                dashboard · log · view · monitor
```

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## License

[MIT](https://choosealicense.com/licenses/mit/)
