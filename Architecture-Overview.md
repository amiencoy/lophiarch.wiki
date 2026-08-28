# Architecture Overview

Reconnator separates interaction, AI tool selection, MCP registration, scanner
execution, and reporting into distinct components.

```mermaid
flowchart TD
    U[Telegram user] --> B[bot.py]
    B --> G[Gemini API]
    G --> A[MCPAgent]
    A --> M[mcp_server.py]
    M --> W[Ephemeral scanner workers]
    W --> S[In-memory scan results]
    S --> R[ReportLab PDF]
    R --> U
```

## Components

### Telegram Controller

`src/bot.py` receives Telegram messages, sends them to the AI layer, orders
returned tool calls, executes them through MCP, and returns summaries or PDF
reports to the originating chat.

When multiple tool calls are returned, the current controller sorts them using
this priority:

1. Subdomain reconnaissance
2. Nmap
3. Nuclei
4. Ffuf
5. PDF report generation

Although the AI can request multiple tools in one response, the current bot
executes the sorted calls sequentially.

### AI and MCP Client

`src/modules/agent_core.py`:

- Starts `src/mcp_server.py` through an MCP stdio transport.
- Discovers MCP tools dynamically.
- Converts the MCP schemas to function tools for the Gemini-compatible API.
- Sends the user request and available tools to Gemini.
- Executes the selected MCP tool through the active client session.

### MCP Server

`src/mcp_server.py` registers the current tool surface:

- `execute_subdomain_recon`
- `execute_nmap`
- `execute_nuclei`
- `execute_ffuf`
- `create_pdf_report`

It also keeps scan results in process memory until a PDF is generated. After a
successful report, the in-memory results are cleared.

### Scanner Workers

Scanner modules use asynchronous subprocesses to start disposable containers:

- `reconnator-nmap:latest`
- `reconnator-ffuf:latest`
- `reconnator-nuclei:latest`
- `projectdiscovery/subfinder:latest`
- `projectdiscovery/dnsx:latest`

The `--rm` flag removes workers after execution. The worker images and Docker
daemon remain outside the main application process.

### Reporting

`src/modules/report_generator.py` converts accumulated scan data into a
ReportLab PDF under `generated_reports/`. The Telegram controller sends the
resulting file back to the user.

## Trust Boundaries

- Telegram input crosses into the AI and tool-selection layer.
- Gemini receives user prompts and tool schemas.
- Scanner arguments cross into Docker CLI commands.
- Mounting `/var/run/docker.sock` gives the main container substantial control
  over the host Docker daemon.
- Scan results may contain sensitive infrastructure information.
- The current scan memory is process-local and not a durable database.

Changes across these boundaries require explicit security review.
