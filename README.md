<div align="center">

<h1>MCP Lens (v2.6.0)</h1>

<p>Zero-dependency Python 3.10+ stdio/SSE traffic sniffer, BPE token-weight schema auditor, JSON Schema minifier, dual-theme web cockpit, and stdio JSON-RPC 2.0 server for the Model Context Protocol.</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Python: >=3.10](https://img.shields.io/badge/Python-%3E%3D3.10-3776AB.svg?style=flat-square)](pyproject.toml)
[![Version: 2.6.0](https://img.shields.io/badge/Version-2.6.0-2ea44f.svg?style=flat-square)](src/mcp_lens/__init__.py)
[![Dependencies: 0](https://img.shields.io/badge/Dependencies-0-lightgrey.svg?style=flat-square)](pyproject.toml)

</div>

![MCP Lens Hero Banner](assets/hero-banner.svg)

| Version | Default endpoint | Stdio MCP tools | Runtime dependencies |
| :--- | :--- | :--- | :--- |
| `2.6.0` | `http://127.0.0.1:8109` | `6` | `0` (Python standard library only) |

- **Zoth Studio v2 Route**: [https://zoth.nullai.tech/tools/mcp-lens](https://zoth.nullai.tech/tools/mcp-lens)
- **Repository**: [https://github.com/1nc0gn30/mcp-lens](https://github.com/1nc0gn30/mcp-lens)
- **Default Loopback Endpoint**: `http://127.0.0.1:8109`

---

## 30-Second Quickstart

```bash
git clone https://github.com/1nc0gn30/mcp-lens.git
cd mcp-lens

# Launch the Web Cockpit & Telemetry Server on 127.0.0.1:8109 (both forms run the same server)
python3 server.py --port 8109
python3 server.py serve --port 8109

# Or via the CLI wrapper
./bin/mcp-lens serve --host 127.0.0.1 --port 8109
```

Open `http://127.0.0.1:8109` in a browser.

---

## What It Does

Large MCP tool registries can consume thousands of context-window tokens per agent turn before any tool runs. `mcp-lens` instruments MCP servers without modifying client or server source code:

- **Transparent Stdio Proxy (`StdioProxy`)**: Wraps any child MCP stdio command (`mcp-lens proxy -- <cmd>`), tapping inbound and outbound newline-delimited JSON-RPC 2.0 frames into a thread-safe ring buffer (`TrafficStore`) with a bounded worker queue (`queue.Queue(maxsize=256)`) for remote forwarding.
- **BPE Token Estimator (`MCPTrafficAnalyzer`)**: Estimates token overhead across `initialize`, `tools/list`, `tools/call`, `resources/read`, and `prompts/get` frames.
- **Lossless Schema Minifier (`SchemaMinifier`)**: Strips redundant schema boilerplate, verbose examples, and multi-paragraph docstrings while preserving structural JSON Schema constraints (`type`, `properties`, `required`, `enum`).
- **Interactive Tool Replay (`/api/replay`)**: Replays MCP `tools/call` payloads directly against the local `:8109` daemon (recording inbound/outbound frames live) with deterministic in-browser fallback when offline.
- **Real Stdio MCP Server (`mcp-lens mcp`)**: Exposes 6 JSON-RPC 2.0 tools over stdio (`mcp_audit_schema_tokens`, `mcp_minify_schema`, `mcp_parse_frame`, `mcp_get_traffic`, `mcp_replay_tool`, `mcp_diagnostics`).
- **Dual-Theme Zero-Egress Web Cockpit**: Editorial Ivory Light (`#FAF8F3`) and Obsidian Gold Dark (`#08080B`) themes with `?theme=light|dark`, `?embed=1`, and `postMessage` synchronization, zero external CDN requests, and strict DOM `textContent` XSS safety.

---

## Architecture

```mermaid
flowchart LR
    Host[MCP Host Client<br/>Claude Code / Cursor / ZothOS] -- "JSON-RPC 2.0 over stdio" --> Proxy[mcp-lens StdioProxy]
    Proxy -- "child stdio" --> Child[Child MCP Server]
    Proxy -- "tap frames" --> Store[TrafficStore<br/>ring buffer + bounded queue]
    Store --> Server[MCPLensServer<br/>127.0.0.1:8109]
    Server --> UI[Dual-Theme Web Cockpit<br/>SSE /api/events/stream]
```

```text
MCP Host Client (Claude Code / Cursor / ZothOS)
       │  JSON-RPC 2.0 over stdio
       ▼
  mcp-lens StdioProxy ──► TrafficStore / bounded queue ──► MCPLensServer (127.0.0.1:8109)
       │                                                       ├── Strict Host/Origin 403 + CSP
       ▼                                                       ├── MCPTrafficAnalyzer + SchemaMinifier
  Child MCP Server                                             └── SSE /api/events/stream + Dual-Theme UI
```

---

## CLI, Braille TUI & Stdio MCP Commands

| Command | Purpose |
| :--- | :--- |
| `mcp-lens serve --host 127.0.0.1 --port 8109` | Start standalone Web Cockpit & REST/SSE server |
| `mcp-lens proxy --port 8109 -- npx -y @modelcontextprotocol/server-filesystem /tmp` | Wrap a child MCP server (embedded cockpit on `:8109`) |
| `mcp-lens --no-server -- python3 my_mcp_server.py` | Shorthand proxy (headless stdio forwarding to an existing `:8109` daemon) |
| `mcp-lens mcp` | Run real stdio JSON-RPC 2.0 MCP server (6 tools) |
| `mcp-lens desktop` | Launch desktop workstation (Electron wrapper or local browser) |
| `mcp-lens --status` / `mcp-lens --json` | Inspect live daemon status and token savings |
| `mcp-lens status --port 8109 --json` | Inspect status of the daemon on a given port, as JSON |
| `mcp-lens-tui --status` | Live Unicode U+2800 Braille TUI telemetry inspector |
| `mcp-lens-tui --json --benchmark` | TUI telemetry as JSON, plus local minification benchmark |
| `mcp-lens test` | Run internal parser, BPE estimator, and schema minifier diagnostics |

### Stdio MCP Tools (`mcp-lens mcp`)

| Tool | Purpose |
| :--- | :--- |
| `mcp_audit_schema_tokens` | Compute raw vs minified BPE token weights and savings across one or more tool schemas |
| `mcp_minify_schema` | Minify an MCP tool schema while preserving `type`, `properties`, `required`, and `enum` |
| `mcp_parse_frame` | Parse and classify a raw JSON-RPC 2.0 frame string with byte size and token count |
| `mcp_get_traffic` | Fetch recent captured frames from `:8109` or in-process `TrafficStore` |
| `mcp_replay_tool` | Replay a `tools/call` invocation via `:8109` or deterministic in-process simulator |
| `mcp_diagnostics` | Report MCP Lens `v2.6.0` capabilities and `:8109` daemon health |

---

## REST API & Security Invariants

All endpoints enforce strict loopback `Host` validation (`127.0.0.1[:port]`, `localhost[:port]`, `[::1][:port]`), exact-port browser `Origin` allowlisting (`:<activePort>` and `:3000`) across `GET`/`HEAD`/`POST`/`OPTIONS`, a `1 MiB` (`1,048,576 B`) POST body limit (`413`), HTTP/1.1 `Transfer-Encoding: chunked` support, `400` on malformed JSON or invalid `?limit=`, disabled directory listing (`404`), stripped Python version (`Server: MCPLens/2.6`), and all 4 security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy`).

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` / `HEAD` | `/` | Dual-theme Web Cockpit (`public/index.html`) |
| `GET` / `HEAD` | `/health`, `/api/health` | Service health, dynamic bound port, version (`2.6.0`), uptime |
| `GET` / `HEAD` | `/api/stats` | Frame count, bytes streamed, `discovered_tools_count`, raw token overhead, savings |
| `GET` / `HEAD` | `/api/traffic?limit=100&topic=tools/call` | Recent captured JSON-RPC 2.0 frames (`limit` clamped `1..1000`) |
| `GET` / `HEAD` | `/api/tools` | Per-tool token audit (`total_tokens_raw`, `total_tokens_saved`, `overall_savings_percent`) |
| `GET` | `/api/events/stream` | Real-time Server-Sent Events (SSE) frame stream |
| `GET` | `/llms.txt`, `/.well-known/mcp.json` | Agent discovery manifests (CLI list, version `2.6.0`, `toolCount` 6) |
| `POST` | `/api/minify` | Minify an MCP tool JSON schema (`{"tool": {...}}`) and return token delta |
| `POST` | `/api/replay` | Replay a `tools/call` invocation (`{"tool_name": "...", "arguments": {...}}`) |
| `POST` | `/api/frame` | Ingest a tapped JSON-RPC frame (`{"direction": "inbound", "raw_line": "..."}`) |

---

## Testing & Verification

```bash
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src python3 -m pytest -v
./bin/mcp-lens --version
./bin/mcp-lens test
./bin/mcp-lens --json
./bin/mcp-lens-tui --json
```

---

<details>
<summary>Repository tree</summary>

```text
mcp-lens/
├── assets/hero-banner.svg      # README hero banner
├── bin/mcp-lens                # CLI wrapper (serve, proxy, mcp, desktop, status, test)
├── bin/mcp-lens-tui            # Braille TUI telemetry inspector
├── electron/main.cjs           # Desktop workstation wrapper
├── prompts/                    # Prompt assets
├── public/                     # Web Cockpit (index.html, lens_engine.js, style.css)
│   ├── .well-known/mcp.json    # MCP discovery manifest
│   └── llms.txt                # Agent discovery file
├── server.py                   # Standalone server entrypoint (default port 8109)
├── src/mcp_lens/               # Package (analyzer, cli, mcp_server, proxy, server)
├── tests/                      # pytest suite (unit, security, HTTP hardening, CLI, MCP)
├── LICENSE                     # MIT
├── netlify.toml                 # Static hosting config
├── package.json                # Scripts: start, serve, mcp, test
└── pyproject.toml              # Build metadata (requires-python >=3.10, zero dependencies)
```

</details>

---

## Support & License

100% free and open-source software under the MIT License (zero paywalls or telemetry).

- **Buy Us a Coffee (Stripe)**: [https://buy.stripe.com/3cIfZg27PdKo2D64Ocfw40X](https://buy.stripe.com/3cIfZg27PdKo2D64Ocfw40X)
- **Solana Tip Address**: `GG2eQbVh8ut1BK6j1A2tz7pSySdLpD38BgyEhGcxdXoK` (`solana:GG2eQbVh8ut1BK6j1A2tz7pSySdLpD38BgyEhGcxdXoK`)
- Engineered by **Neal Frazier Tech** ([@1nc0gn30](https://github.com/1nc0gn30) • [https://github.com/1nc0gn30/mcp-lens](https://github.com/1nc0gn30/mcp-lens)) • **NullAI Platform** ([https://nullai.tech](https://nullai.tech))
