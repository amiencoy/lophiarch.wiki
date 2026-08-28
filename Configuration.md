# Configuration

## Environment Variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` | Yes | Authenticates the Telegram bot used by `aiogram`. |
| `GEMINI_API_KEY` | Yes | Authenticates requests to the Gemini-compatible API. |
| `TELEGRAM_CHAT_ID` | Deployment-dependent | Available in the example and Helm Secret; current message handling replies to the originating chat. |

Create a local configuration from the example:

```bash
cp .env.example .env
```

Do not commit real values. The repository `.gitignore` excludes `.env`, but
contributors must still review commits and logs for accidental secrets.

## Worker Image Names

The current scanner modules expect these exact tags:

| Capability | Image |
| --- | --- |
| Nmap | `reconnator-nmap:latest` |
| Ffuf | `reconnator-ffuf:latest` |
| Nuclei | `reconnator-nuclei:latest` |
| Subfinder | `projectdiscovery/subfinder:latest` |
| dnsx | `projectdiscovery/dnsx:latest` |

If a custom build uses different names, update the corresponding engine module
or retag the image.

## Nmap Modes

| Mode | Current behavior |
| --- | --- |
| `quick` | Adds `-F` for the common-port set. |
| `default` | Uses service detection with `-sV -Pn`. |
| `deep` | Adds all-port scanning and default scripts with `-p- -sC`. |

All modes request XML output for parsing.

## Ffuf Modes

| Mode | Wordlist |
| --- | --- |
| `quick` or `default` | `/wordlists/quick.txt` |
| `deep` | `/wordlists/deep.txt` |

The custom image downloads its wordlists from SecLists during image build.

## Helm Values

The current chart exposes:

```yaml
image:
  repository: reconnator
  tag: "v2"
  pullPolicy: IfNotPresent

telegram:
  botToken: ""
  chatId: ""

ai:
  geminiApiKey: ""
```

Override secrets at installation time or through a secure values workflow.
Avoid committing plaintext production values.

## Generated Reports

PDFs are created in `generated_reports/`. The directory is ignored by Git.
Inside a disposable main container, reports disappear when the container is
removed unless a volume is mounted.
