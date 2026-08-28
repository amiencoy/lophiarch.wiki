# Reconnator Wiki

Reconnator is an AI-assisted reconnaissance and security-automation tool that
uses Telegram as its ChatOps interface, Gemini for tool selection, the Model
Context Protocol (MCP) for tool exposure, and disposable Docker containers for
scanner execution.

This Wiki contains operational and development documentation for the current
2.0 architecture.

> Reconnator is intended only for systems you own or are explicitly authorized
> to assess. Do not use it for unauthorized access, destructive testing, or
> disruption.

## Start Here

- [Getting Started](Getting-Started)
- [Architecture Overview](Architecture-Overview)
- [Configuration](Configuration)
- [Deployment](Deployment)
- [Scanner and Tool Integrations](Scanner-and-Tool-Integrations)
- [Security and Responsible Use](Security-and-Responsible-Use)
- [Troubleshooting](Troubleshooting)
- [Development and Contributing](Development-and-Contributing)
- [Frequently Asked Questions](Frequently-Asked-Questions)

## Current Capabilities

- Telegram-based natural-language interaction.
- Gemini-powered MCP tool selection.
- Subdomain enumeration with Subfinder and an AlienVault OTX fallback.
- dnsx filtering for active subdomains.
- Nmap service and port discovery.
- Nuclei template-based vulnerability scanning.
- Ffuf content discovery with bundled SecLists wordlists.
- In-memory scan aggregation and PDF generation with ReportLab.
- Docker and Helm-based deployment options.
- Automated main-image publishing to GitHub Container Registry.

## Project Status

Reconnator is under active development. The latest commit on `main` is the
currently supported version until formal versioned releases are introduced.
Interfaces, configuration, and deployment behavior may still change.

## Project Links

- [Source repository](https://github.com/amiencoy/Reconnator)
- [Issue tracker](https://github.com/amiencoy/Reconnator/issues)
- [Security policy](https://github.com/amiencoy/Reconnator/security/policy)
- [Contributing guidelines](https://github.com/amiencoy/Reconnator/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/amiencoy/Reconnator/blob/main/CODE_OF_CONDUCT.md)
- [Sponsor Reconnator](https://github.com/sponsors/amiencoy)

Reconnator is available under your choice of the MIT License or Apache License
2.0: `MIT OR Apache-2.0`.
