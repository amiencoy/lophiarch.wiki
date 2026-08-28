# Troubleshooting

## Bot Fails During Startup

### Missing or invalid Telegram token

Symptoms may include token validation or authentication errors when
`src/bot.py` initializes.

Check:

```bash
grep -E '^(TELEGRAM_BOT_TOKEN|GEMINI_API_KEY)=' .env
```

Do not paste the values into an issue. Rotate any token that has been exposed.

### Python cannot import project modules

Run the bot from the repository root:

```bash
python src/bot.py
```

Verify dependencies:

```bash
python -m pip install -r requirements.txt
python -m compileall src
```

## Docker Errors

### Cannot connect to the Docker daemon

Confirm Docker is running:

```bash
docker info
```

When the bot runs in a container, confirm the socket mount exists:

```bash
docker inspect reconnator-bot --format '{{json .Mounts}}'
```

### Permission denied on docker.sock

The process lacks access to the Docker socket. Review host permissions and the
container runtime configuration. Do not make the socket world-writable as a
quick fix.

### Worker image not found

Build the missing image:

```bash
docker build -f Dockerfile.nmap -t reconnator-nmap:latest .
docker build -f Dockerfile.ffuf -t reconnator-ffuf:latest .
docker build -f Dockerfile.nuclei -t reconnator-nuclei:latest .
```

List expected images:

```bash
docker image ls --format '{{.Repository}}:{{.Tag}}' | grep reconnator
```

## Gemini Errors

- `401` or `403`: verify the API key and account permissions.
- `429`: reduce request frequency and check provider quota.
- Unexpected model errors: verify that the model configured in
  `src/modules/agent_core.py` is available to the account.
- Network failures: confirm outbound HTTPS access to the Gemini API.

Sanitize provider responses before sharing logs publicly.

## Empty Scanner Results

Empty output does not always mean the target is secure.

Check:

- Target formatting and DNS resolution.
- Authorization-scoped network access.
- Scanner container logs or stderr.
- Whether a WAF, rate limit, firewall, or timeout affected the scan.
- Whether the selected mode is appropriate.
- Whether upstream images or templates changed.

## PDF Is Not Sent

Confirm that:

- At least one scanner ran before `create_pdf_report`.
- `generated_reports/` is writable.
- The bot can read the generated path.
- Telegram accepts the resulting document.

Container logs may show `Failed to send PDF` when delivery fails.

## Helm Pod Does Not Start

```bash
helm lint deploy/helm
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

The current chart requires `/var/run/docker.sock` on the node. Containerd-only
nodes will not satisfy this requirement by default.

## Opening a Bug Report

Use the Bug Report issue form and include:

- Commit or image tag.
- Deployment method and environment.
- Minimal authorized reproduction.
- Expected and actual behavior.
- Sanitized logs.

Report suspected security vulnerabilities privately instead.
