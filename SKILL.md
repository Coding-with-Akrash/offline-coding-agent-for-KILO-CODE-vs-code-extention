---
name: "offline-kilo-coding-agent"
description: "A fully offline Orchestrator + Sub-Agent Delegation System for Kilo Code (VS Code Extension) that runs entirely on local hardware via Ollama with zero external network calls."
---

# Offline Kilo Coding Agent Skill

This skill provides a complete offline-first agent system for Kilo Code, including an Orchestrator agent, Pattern Mentor sub-agent, and an offline MCP server for workspace analysis and coding habit tracking.

## Requirements (Local Only)

All components run locally with **zero external network calls**:

| Component | Requirement |
|-----------|-------------|
| **Ollama** | Installed and running at `http://localhost:11434` |
| **Python** | Python 3.10+ (for MCP server and chat server) |
| **VS Code** | With Kilo Code extension installed |
| **Git** | For version control |
| **Tool-capable Model** | Model supporting tool calling (e.g., `qwen2.5-coder:1.5b`, `qwen2.5:3b`) |

### Local Model Setup

```bash
# Pull required models
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5:3b

# Start Ollama server
ollama serve
```

## MCP Server

The offline MCP server (`server.py`) implements JSON-RPC 2.0 over stdio with four tools:

| Tool | Description | Required Input |
|------|-------------|----------------|
| `analyze_and_index_workspace` | Parse `.py`/`.ipynb` files, extract AST metrics, update LanceDB vectors | `target_folder` (string) |
| `search_past_assignments` | Search past coursework for reusable logic (SQLite + semantic vectors) | `query` (string), `limit` (int, default 5) |
| `get_coding_dna_history` | Query `coding_dna.db` for recurring developer habits | `category` (string, optional), `limit` (int, default 50) |
| `scaffold_assignment_project` | Create standard project structure (src/, tests/, data/, README.md, etc.) | `target_folder` (string), `project_name` (string, default "assignment") |

### Running the MCP Server

```bash
# From the agent root directory (e.g., C:\LocalAgents\offline-kilo-agent\)
python server.py
```

The server uses only Python standard library — no network access, binds locally via stdio.

## Kilo Code Configuration

Use the provided `.kilo/kilo.jsonc` as your workspace config, or deploy the reference config:

```bash
# Deploy to Kilo config directory
C:\LocalAgents\offline-kilo-agent\install_kilo_agents.bat
```

This installs:
- `%USERPROFILE%\.config\kilo\kilo.jsonc`
- `%USERPROFILE%\.config\kilo\agent\orchestrator-offline.md`
- `%USERPROFILE%\.config\kilo\agent\pattern-mentor.md`

## Agent Definitions

### Orchestrator Offline (Primary Agent)
- **Mode:** `primary`
- **Role:** Single, fast coding agent. Writes code to disk immediately. No delegation.
- **Rules:** No multi-agent delegation. No `@pattern-mentor`. No `@code`. No 4-stage pipeline. Act now — use edit/write tools on first turn.

### Pattern Mentor (Sub-Agent)
- **Mode:** `all`
- **Role:** Inspects workspace files and coding habits strictly offline before implementation. Produces Pre-Code Diagnostic Brief.
- **Required Workflow:**
  1. `analyze_and_index_workspace` — Extract AST metrics, update LanceDB vectors
  2. `get_coding_dna_history` — Query `coding_dna.db` for developer habits
  3. `search_past_assignments` — Retrieve reusable logic from past coursework
  4. Return structured Pre-Code Diagnostic Brief

## Usage

Run Kilo Code with Wi-Fi turned off and Orchestrator Offline mode enabled.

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
Complete the full 4-stage offline pipeline: Pattern audit → conditional scaffolding → modular implementation → final re-index for my assignment at [PATH]. Use @orchestrator-offline to coordinate @pattern-mentor and @code.
```

## Offline Guarantee

- All models run locally via Ollama at `http://localhost:11434`
- MCP server runs locally via stdio (no network binding)
- Chat server runs locally at port `3333` (LAN-only if desired)
- All tools, databases, vectors, and history are local to disk
- No cloud APIs, no remote model providers, no external telemetry

## Verification

Turn off Wi-Fi and disconnect Ethernet, then confirm localhost still responds:
```bash
curl -s http://localhost:11434/api_tags
```

A successful JSON response confirms local-only connectivity.

## Additional Resources

For downloading all required binaries, model files, and offline assets:
**https://github.com/Coding-with-Akrash/offline-portable-LLMs**