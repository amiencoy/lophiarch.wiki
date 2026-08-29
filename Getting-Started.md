# Getting Started

## Prerequisites

- Git
- Python 3.11 or later
- Docker Engine with permission to access its daemon
- A Telegram bot token
- An AI backend: Ollama is the default; a hosted OpenAI-compatible provider is optional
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
TELEGRAM_ALLOWED_CHAT_IDS=replace_with_your_numeric_chat_id

AI_PROVIDER=ollama
AI_MODEL=qwen3:8b
AI_BASE_URL=http://localhost:11434/v1/chat/completions
AI_API_KEY=
AI_TEMPERATURE=0
```

Never commit `.env`. Use development-only credentials while testing changes.

## Prepare the Default Local Model

The default setup uses Ollama with Qwen and does not require a cloud API key:

```bash
ollama pull qwen3:8b
ollama serve
```

When Reconnator itself runs in Docker, point `AI_BASE_URL` to an address that is
reachable from the container, such as
`http://host.docker.internal:11434/v1/chat/completions`. For another local or
hosted backend, choose a supported provider preset or set
`AI_PROVIDER=openai-compatible` with its endpoint, model, and API key.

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
