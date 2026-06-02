# Burp Claude MCP

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/kiki1e/burp-claude-mcp?style=social)](https://github.com/kiki1e/burp-claude-mcp)

Claude Code skill collection for automated web application security testing with Burp Suite MCP Server. Combines the reasoning power of Claude with Burp Suite's tooling to create an AI-driven penetration testing workflow.

## Features

- **25+ MCP Tools** — Full coverage of PortSwigger's official Burp MCP Server
- **10+ Specialized Skills** — IDOR, SQLi, XSS, SSRF, XXE, Auth, Path Traversal, Command Injection, Business Logic, CORS/CSRF
- **5-Phase Workflow** — Scope → Passive → Active → OOB → Report
- **200+ Detection Payloads** — Curated from bug bounty experience and CTF competitions
- **Community-Proven Patterns** — Integrates techniques from projects with 2,000+ combined stars

## Requirements

- [Burp Suite](https://portswigger.net/burp/communitydownload) (Community or Professional)
- [Burp MCP Server Extension](https://github.com/PortSwigger/mcp-server) v1.3.0+
- [Claude Code](https://claude.ai/code)

## Quick Start

### 1. Install Burp MCP Server

```bash
# Download the extension JAR
curl -L -o burp-mcp-all.jar \
  https://github.com/PortSwigger/mcp-server/releases/download/v1.3.0/burp-mcp-all.jar
```

Load in Burp Suite: **Extensions → Add → Java → Select JAR → Next**

### 2. Install This Skill

```bash
git clone https://github.com/kiki1e/burp-claude-mcp.git ~/.claude/skills/burp-claude-mcp
```

Or copy directly:

```bash
cp -r burp-claude-mcp/ ~/.claude/skills/burp-claude-mcp
```

### 3. Configure Claude Code MCP

Add to `~/.mcp.json`:

```json
{
  "mcpServers": {
    "burp": {
      "type": "sse",
      "url": "http://127.0.0.1:9876"
    }
  }
}
```

### 4. Start Testing

```bash
claude
# CLAUDE.md auto-loads, start prompting:
# "Scan proxy history for IDOR vulnerabilities"
# "Test the login endpoint for SQL injection"
# "Analyze all API endpoints from the last 30 minutes"
```

## Skill Collection

| Skill File | Focus | Source Inspiration |
|------------|-------|-------------------|
| `CLAUDE.md` | Main orchestrator, all tools cataloged | PortSwigger/MCP + burp-ai-agent |
| `skills/idor-bola.md` | Authorization bypass testing | burp-ai-agent (62 vuln classes) |
| `skills/sqli.md` | SQL injection (error, boolean, time, UNION) | Claude-Bughunter (574+ patterns) |
| `skills/xss.md` | Cross-site scripting (reflected, stored, DOM) | Burp MCP Security Analysis Toolkit |
| `skills/ssrf.md` | Server-side request forgery | OOB testing patterns |
| `skills/auth.md` | Authentication & session attacks | JWT, OAuth, session fixation |
| `skills/xxe.md` | XML external entity injection | Blind XXE via Collaborator |
| `skills/path-traversal.md` | Directory traversal & LFI | Encoding bypass techniques |
| `skills/command-injection.md` | OS command injection | Time-based & blind detection |
| `skills/business-logic.md` | Business logic & race conditions | Multi-step flow abuse |
| `skills/cors-csrf.md` | CORS misconfig & CSRF | Cross-origin testing |

## Workflow

```
SCOPE        →  Pull proxy history, map attack surface
PASSIVE      →  Regex-filter endpoints, no requests sent
ACTIVE       →  Craft payloads, send via HTTP/1.1 or HTTP/2
OOB          →  Collaborator payloads for blind detection
REPORT       →  Document findings, create Organizer items
```

## Credits

This skill collection draws from:

- [PortSwigger/mcp-server](https://github.com/PortSwigger/mcp-server) — Official Burp MCP extension
- [six2dez/burp-ai-agent](https://github.com/six2dez/burp-ai-agent) (~1,200★) — Burp AI Agent with 62 vuln classes
- [vishvacyber/Claude-Bughunter](https://github.com/vishvacyber/Claude-Bughunter) — 51 skills, 574+ report patterns
- Burp MCP Security Analysis Toolkit — Scope→Triage→Analyze→Report methodology

## License

MIT — Use responsibly. Only test targets you own or have permission to test.
