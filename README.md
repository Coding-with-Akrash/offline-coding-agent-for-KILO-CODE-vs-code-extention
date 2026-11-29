# Offline Coding Agent for Kilo Code (VS Code Extension)

A fully offline Orchestrator + Sub-Agent Delegation System for Kilo Code, the VS Code extension. Runs entirely on local hardware via Ollama, with no external network calls, no cloud APIs, and no internet dependency. Includes an offline MCP server for workspace analysis, coding-dna habit tracking, assignment scaffolding, and semantic search — all local to your machine.

[![M8ven Score](https://m8ven.ai/badge/mcp/coding-with-akrash/offline-coding-agent-for-kilo-code-vs-code-extention-)](https://m8ven.ai/mcp/coding-with-akrash/offline-coding-agent-for-kilo-code-vs-code-extention-?s=readme)
![License](https://img.shields.io/badge/License-MIT-lightgrey)
[![Stars](https://img.shields.io/github/stars/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention?style=social)](https://github.com/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention)
![Repo Views](https://komarev.comgithub/stars/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention?style=social)](https://github.com/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention)
![GitHub Downloads](https://shields.iogithub/stars/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention?style=social)](https://github.com/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention)

## What Is This?

This repository contains an **offline-first agent system** for Kilo Code (VS Code extension). It consists of:

- **Orchestrator Offline** — a primary coding agent that writes code to disk immediately, works fully offline via `http://localhost:11434`, and does not delegate to other agents.
- **Pattern Mentor** — a sub-agent that inspects workspace files and coding habits before any implementation begins, producing a Pre-Code Diagnostic Brief.
- **Offline MCP Server** — a Python stdio MCP server with four tools: `analyze_and_index_workspace`, `search_past_assignments`, `get_coding_dna_history`, and `scaffold_assignment_project`.
- **kilo.jsonc** — Kilo Code workspace configuration wiring everything together with Ollama as the local model provider.

All models, tools, and MCP servers run locally. Zero external network calls. Zero cloud APIs.

## Repository Structure

```
D:\offline coding agent\
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.yml
│       └── feature_request.yml
├── .gitignore
├── .kilo/
│   ├── .gitignore
│   └── kilo.jsonc          # Kilo Code workspace configuration
├── README.md               # This file
├── Android/
│   ├── install.sh
│   ├── start.sh
│   └── uninstall.sh
├── Linux/
│   ├── install.sh
│   ├── start.sh
│   └── uninstall.sh
├── Mac/
│   ├── install.command
│   ├── start.command
│   └── uninstall.command
├── Shared/
│   ├── __pycache__/
│   ├── bin/                # Offline binaries (ollama-windows.exe, llama-server.exe, ggml DLLs, etc.)
│   ├── chat_data/          # Local chat history (JSON)
│   ├── chat_server.py      # Portable Python HTTP chat server (port 3333)
│   ├── config/
│   │   ├── models.json
│   │   └── ui-vendor-assets.json
│   ├── FastChatUI.html     # Dark-mode chat UI
│   ├── logs/
│   ├── models/             # Local GGUF model weights (gitignored)
│   ├── scripts/
│   │   ├── config_query.py
│   │   ├── download-ui-assets.ps1
│   │   ├── download-ui-assets.sh
│   │   └── uninstall-common.sh
│   └── vendor/             # Frontend vendor assets (FontAwesome, Highlight.js, Inter, JetBrainsMono, Marked, PDF.js)
└── Windows/
    ├── install.bat
    ├── install-core.ps1
    ├── start-fast-chat.bat
    ├── uninstall.bat
    └── uninstall-core.ps1
```

### Related Files Outside This Repository

The following files live at `C:\LocalAgents\offline-kilo-agent\` and are referenced by this README but are **not** part of this repository:

| File | Purpose |
|------|---------|
| `kilo_configs\kilo.jsonc` | Offline Kilo Code config with MCP server and model declarations |
| `kilo_configs\orchestrator-offline.md` | Orchestrator Offline agent definition |
| `kilo_configs\pattern-mentor.md` | Pattern Mentor agent definition |
| `install_kilo_agents.bat` | Batch installer that copies configs to `%USERPROFILE%\.config\kilo\` |
| `ORCHESTRATOR_GUIDE.md` | Quick-start guide with test prompts and troubleshooting |
| `server.py` | Offline MCP server (stdio, JSON-RPC 2.0) |

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **VS Code** | Visual Studio Code with the Kilo Code extension installed |
| **Kilo Code** | VS Code extension (kilo.ai) configured for local/offline use |
| **Ollama** | Installed and running at `http://localhost:11434` |
| **Python** | Python 3.10+ (for the MCP server and chat server) |
| **Git** | For version control and pushing to GitHub |
| **Tool-capable model** | A model that supports tool calling (e.g. `qwen2.5-coder:1.5b`, `qwen2.5:3b`) |

### Model Requirements

Tool-capable models are required for agent delegation and MCP tool use. Declare each model in `kilo.jsonc` under `provider.ollama.models` with `"tool_call": true` if it should be used for agent/tool workflows.

Models installed in the reference offline-kilo-agent setup:
- `ollama/phi3-local:latest` — default model (ask + code)
- `ollama/gemma2-2b-local:latest` — small model
- `ollama/qwen2.5-coder:1.5b` — tool-capable (current workspace config)
- `ollama/qwen2.5:3b` — tool-capable

To install a model:
```bash
ollama pull qwen2.5-coder:1.5b
```

## Step-by-Step Installation

### 1. Install Ollama

Download and install Ollama from https://ollama.com, then start it:

```bash
ollama serve
```

Verify it is running:
```bash
curl http://localhost:11434/api_tags
```

### 2. Pull a Tool-Capable Model

```bash
ollama pull qwen2.5-coder:1.5b
```

### 3. Install Kilo Code Extension

Install the Kilo Code extension in VS Code from the VS Code Marketplace.

### 4. Configure kilo.jsonc

Copy `.kilo/kilo.jsonc` into your workspace (or use the reference config at `C:\LocalAgents\offline-kilo-agent\kilo_configs\kilo.jsonc` and run `install_kilo_agents.bat` to deploy it to `%USERPROFILE%\.config\kilo\`).

### 5. Install Agent Definitions

Run the offline installer to copy agent prompt files to your Kilo config directory:

```cmd
C:\LocalAgents\offline-kilo-agent\install_kilo_agents.bat
```

This installs:
- `%USERPROFILE%\.config\kilo\kilo.jsonc`
- `%USERPROFILE%\.config\kilo\agent\orchestrator-offline.md`
- `%USERPROFILE%\.config\kilo\agent\pattern-mentor.md`

### 6. Start Ollama in the Background

On Windows, run:
```cmd
D:\python\my offline LLM\Windows\start-fast-chat.bat
```

Or start Ollama directly:
```bash
ollama serve
```

### 7. Verify Offline Operation

Turn off Wi-Fi and disconnect Ethernet, then confirm localhost still responds:
```bash
curl -s http://localhost:11434/api_tags | head
```

## kilo.jsonc Configuration Explanation

The workspace-level config at `.kilo/kilo.jsonc`:

```jsonc
{
  "$schema": "https://app.kilo.ai/config.json",
  "model": "ollama/qwen2.5-coder:1.5b",
  "small_model": "ollama/qwen2.5-coder:1.5b",
  "permission": {
    "edit": "allow",
    "webfetch": "allow",
    "bash": {
      "python -c *": "allow",
      "pip install *": "allow",
      "git init *": "allow",
      "git add *": "allow",
      "git status *": "allow",
      "git diff *": "allow",
      "node *": "allow",
      "npx *": "allow"
    },
    "external_directory": {
      "D:\\nexa\\*": "allow"
    }
  },
  "provider": {
    "ollama": {
      "name": "Ollama Local",
      "options": {
        "baseURL": "http://localhost:11434/v1",
        "apiKey": "ollama"
      },
      "models": {
        "qwen2.5-coder:1.5b": {
          "name": "Qwen2.5 Coder 1.5B",
          "tool_call": true
        }
      }
    }
  },
  "agent": {
    "ask": {
      "model": "ollama/qwen2.5-coder:1.5b"
    },
    "code": {
      "model": "ollama/qwen2.5-coder:1.5b"
    }
  }
}
```

### Key Sections

| Section | Purpose |
|---------|---------|
| `$schema` | JSON schema URL for kilo.ai config validation |
| `model` / `small_model` | Default models used by Kilo Code |
| `permission.edit` | Allow file edits (`"allow"`) |
| `permission.webfetch` | Allow web fetch (`"allow"`) |
| `permission.bash` | Allowlisted bash commands (Python, pip, git, node, etc.) |
| `permission.external_directory` | Allowed external directories (e.g. `D:\nexa\*`) |
| `provider.ollama.options.baseURL` | Ollama endpoint (`http://localhost:11434/v1`) |
| `provider.ollama.models` | Declared models available to Kilo Code |
| `agent.ask` / `agent.code` | Model assignment for ask and code agent modes |

The reference config at `C:\LocalAgents\offline-kilo-agent\kilo_configs\kilo.jsonc` additionally includes an MCP server section:

```jsonc
"mcp": {
  "offline-pattern-agent": {
    "type": "local",
    "command": [
      "C:\\LocalAgents\\offline-kilo-agent\\.venv\\Scripts\\python.exe",
      "C:\\LocalAgents\\offline-kilo-agent\\server.py"
    ],
    "enabled": true,
    "timeout": 15000
  }
}
```

## Usage with 3 Test Prompts

Run Kilo Code with Wi-Fi turned off and Orchestrator Offline mode enabled. Replace `[PATH]` with your actual assignment folder path.

### Prompt 1: Pre-Code Diagnostic Brief

```
Analyze my past university assignments and create a Pre-Code Diagnostic Brief for a new Python assignment folder at [PATH]. Use @pattern-mentor to inspect workspace, check coding DNA history, and search past assignments.
```

### Prompt 2: Scaffold Assignment Project

```
Scaffold a new assignment project with standard structure (src/, tests/, data/, README.md) using scaffold_assignment_project via the offline MCP server, then generate modular Python code with type hints, docstrings, and try/except blocks.
```

### Prompt 3: Full 4-Stage Offline Pipeline

```
Complete the full 4-stage offline pipeline: Pattern audit ? conditional scaffolding ? modular implementation ? final re-index for my assignment at [PATH]. Use @orchestrator-offline to coordinate @pattern-mentor and @code.
```

## Agent Definitions

### Orchestrator Offline

- **Mode:** `primary`
- **Color:** `#3B82F6`
- **Role:** Single, fast coding agent. Writes code to disk immediately. Does not delegate. Works fully offline via `http://localhost:11434`.
- **Rules:** No multi-agent delegation. No `@pattern-mentor`. No `@code`. No 4-stage pipeline. Act now — use edit/write tools on the first turn. MCP server is optional, not required before coding.

### Pattern Mentor

- **Mode:** `all`
- **Color:** `#10B981`
- **Role:** Inspects workspace files and coding habits strictly offline before any implementation begins. Produces a Pre-Code Diagnostic Brief. No code is written, no edits are made.
- **Local Paths:**
  - Agent root: `C:\LocalAgents\offline-kilo-agent\`
  - Coding DNA database: `C:\LocalAgents\offline-kilo-agent\coding_dna.db`
  - Virtual environment Python: `C:\LocalAgents\offline-kilo-agent\.venv\Scripts\python.exe`
- **Offline Constraint:** 100% offline operation. Zero external network calls. Zero cloud APIs.
- **Required Workflow:**
  1. `analyze_and_index_workspace` — Extract `.py` and `.ipynb` AST metrics, update local LanceDB vectors.
  2. `get_coding_dna_history` — Query `coding_dna.db` for recurring developer habits.
  3. `search_past_assignments` — Retrieve reusable logic from past coursework.
  4. Return a structured Pre-Code Diagnostic Brief.
- **Execution Modes:** Standalone or delegated sub-agent.

## MCP Server Tools

The offline MCP server (`server.py`) implements JSON-RPC 2.0 over stdio with four local tools:

| Tool | Description | Required Input |
|------|-------------|----------------|
| `analyze_and_index_workspace` | Parse `.py` and `.ipynb` files, extract AST metrics (function count, class count, imports, type hints, try/except, complexity), update local LanceDB vectors | `target_folder` (string) |
| `search_past_assignments` | Search past coursework assignments for reusable logic (SQLite + semantic vector matches) | `query` (string), `limit` (integer, default 5) |
| `get_coding_dna_history` | Query `coding_dna.db` for recurring developer habits (naming, indentation, anti-patterns, mistakes) | `category` (string, optional), `limit` (integer, default 50) |
| `scaffold_assignment_project` | Create standard project structure (`src/`, `tests/`, `data/`, `README.md`, `requirements.txt`, `__init__.py`) | `target_folder` (string), `project_name` (string, default `"assignment"`) |

The MCP server uses only the Python standard library. No network access. It binds locally via stdio and requires no external connectivity.

## Offline Guarantee

This setup is designed for **100% offline operation with zero external network calls**:

- All models run locally via Ollama at `http://localhost:11434`
- The MCP server runs locally via stdio (no network binding)
- The chat server runs locally at port `3333` (LAN-only if desired)
- All tools, databases, vectors, and history are local to disk
- No cloud APIs, no remote model providers, no external telemetry

To verify offline operation:
1. Turn off Wi-Fi and disconnect Ethernet
2. Run `curl -s http://localhost:11434/api_tags` — a successful JSON response confirms local-only connectivity
3. Start `server.py` and confirm it binds without reaching out to the network

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Ollama not responding at `http://localhost:11434` | Start the Ollama service (`ollama serve`), then re-run `curl http://localhost:11434/api_tags` |
| Model not found in Kilo Code | Run `ollama pull <model-name>`, then add a matching entry under `provider.ollama.models` in `kilo.jsonc` and reload VS Code |
| MCP server fails to start | Run `C:\LocalAgents\offline-kilo-agent\server.py` from `C:\LocalAgents\offline-kilo-agent\` and confirm no external network access is required |
| Wi-Fi cannot be disabled | Disable all wireless adapters and disconnect Ethernet; verify `http://localhost:11434` still responds |
| Paths do not resolve | Ensure all paths point to `C:\LocalAgents\offline-kilo-agent\` and `http://localhost:11434` |
| Permission denied on file edits | Check `permission.edit` is set to `"allow"` in `kilo.jsonc` |
| Git push fails due to authentication | Configure a GitHub personal access token or use SSH key authentication; see "Pushing to GitHub" below |

## Pushing to GitHub

Target repository:
```
https://github.com/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention-.git
```

Initialize and push:

```bash
git init
git remote add origin https://github.com/Coding-with-Akrash/offline-coding-agent-for-KILO-CODE-vs-code-extention-.git
git add README.md .kilo/kilo.jsonc .gitignore
git commit -m "Add comprehensive README and Kilo Code offline agent configuration"
git push -u origin main
```

If `git remote add` or `git push` fails due to permissions, configure a GitHub personal access token (PAT) or SSH key, then retry. Heavy binaries (`Shared/bin/*.dll`, `Shared/models/*.gguf`) and local runtime data (`Shared/chat_data/`, `Shared/logs/`) are excluded via `.gitignore`.

## License

This project is provided as-is for offline, local-first AI-assisted coding. No external dependencies or cloud services required.
