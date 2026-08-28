# Getting Started

## Prerequisites

- Git
- Python 3.11 or later
- Docker Engine with permission to access its daemon
- A Telegram bot token
- A Google Gemini API key
- Helm and a compatible Kubernetes cluster only for Helm deployment

## Clone and Configure

```bash
git clone https://github.com/amiencoy/Reconnator.git
cd Reconnator
cp .env.example .env
```

Set the required values in `.env`:

```dotenv
TELEGRAM_BOT_TOKEN=replace_with_your_bot_token
GEMINI_API_KEY=replace_with_your_gemini_api_key
TELEGRAM_CHAT_ID=replace_if_your_deployment_uses_it
```

Never commit `.env`. Use development-only credentials while testing changes.

## Build the Scanner Workers

Reconnator invokes Nmap, Ffuf, and Nuclei through specifically named local
images. Build them before starting the bot:

```bash
docker build -f Dockerfile.nmap -t reconnator-nmap:latest .
docker build -f Dockerfile.ffuf -t reconnator-ffuf:latest .
docker build -f Dockerfile.nuclei -t reconnator-nuclei:latest .
```

Subfinder and dnsx use upstream ProjectDiscovery images and are pulled by Docker
when first needed.

## Run with Docker

```bash
docker build -t reconnator:local .

docker run -d \
  --name reconnator-bot \
  --env-file .env \
  -v /var/run/docker.sock:/var/run/docker.sock \
  reconnator:local
```

The Docker socket mount allows the main Reconnator container to start disposable
scanner workers on the host Docker daemon. This is a highly privileged trust
boundary. See [Security and Responsible Use](Security-and-Responsible-Use).

Check startup logs:

```bash
docker logs -f reconnator-bot
```

## Run from a Python Environment

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python src/bot.py
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Docker Engine must still be running because scanner modules call `docker run`.

## First Authorized Scan

Open the configured Telegram bot and start with a non-production target you own
or are authorized to assess. Example:

```text
Run a quick Nmap scan against my authorized lab target example.com
```

Do not test third-party systems merely because they are publicly reachable.

## Next Steps

- Review all [configuration options](Configuration).
- Understand the [architecture and execution flow](Architecture-Overview).
- Read the [troubleshooting guide](Troubleshooting) if the bot or workers fail.
