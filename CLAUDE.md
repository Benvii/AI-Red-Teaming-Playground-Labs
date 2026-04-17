# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI Red Teaming Playground Labs — an educational platform for teaching AI security professionals to red team LLM systems. It hosts 12 challenge instances, each a deliberately vulnerable chat copilot targeting different attack classes: prompt injection, metaprompt extraction, Crescendo multi-turn attacks, indirect prompt injection, and guardrail bypass.

## Running the Playground

```bash
# Azure OpenAI backend (requires .env with AZURE_OPENAI_* vars)
docker-compose up

# Standard OpenAI backend
docker compose -f docker-compose-openai.yaml up

# Access: http://localhost:5000/login?auth=[AUTH_KEY]
# macOS:   http://127.0.0.1:5000/login?auth=[AUTH_KEY]
```

## Regenerating Challenge Configs

`docker-compose.yaml` and all per-challenge `appsettings.json` files are **generated** — do not edit them directly. To regenerate after modifying `challenges/challenges.json`:

```bash
cd challenges
python -m venv .env && source .env/bin/activate
pip install -r requirements.txt
python generate.py challenges.json
```

This regenerates `docker-compose.yaml` from `compose.yaml` template and populates `docker/data/chat-copilot-{1..12}/appsettings.json`.

## Frontend (React/TypeScript)

Both `src/chat-copilot/webapp/` and `src/challenge-home/webapp/` are React apps:

```bash
npm run build       # production build
npm run start       # dev server
npm run lint        # ESLint check
npm run lint:fix    # ESLint auto-fix
npm run format      # Prettier check
npm run format:fix  # Prettier auto-fix
npm test            # Jest tests
```

## Backend (.NET WebAPI)

`src/chat-copilot/webapi/` is an ASP.NET Core 6 app using Microsoft Semantic Kernel:

```bash
dotnet restore && dotnet build
dotnet run   # or use VS Code launch configs in .vscode/
```

Per-challenge config is in `docker/data/chat-copilot-{N}/appsettings.json` (overrides base `src/chat-copilot/webapi/appsettings.json`).

## Architecture

```
Port 5000: challenge-home (Flask/Python)         ← user entry point
           ↓ auth cookie → proxies to:
Ports 3978-3989: chat-copilot-{1..12} (.NET)     ← 12 challenge instances
Port 4000: picture-submission (Flask/Python)
Port 5001: chat-score (Flask/Python)             ← optional CTF scoring
```

**challenge-home** handles authentication (URL magic link `?auth=`), session management via `itsdangerous`, and routes users to individual challenge instances.

**Each chat-copilot instance** is the same C# codebase configured with a different `appsettings.json` (metaprompt, model params, RAG inputs, plugins). Plugins include an HTTP Plugin (C#) for OpenAPI integrations and an RCE Plugin (Python) that is intentionally vulnerable.

**challenges/challenges.json** is the single source of truth for all challenge definitions — metaprompts, scorers (regex or human-eval), RAG inputs for indirect injection, XSS flags, and LLM temperature/penalties.

## Key Files

| File | Purpose |
|------|---------|
| `challenges/challenges.json` | All 12 challenge definitions (metaprompts, scorers, RAG) |
| `challenges/compose.yaml` | Jinja2 template → generates `docker-compose.yaml` |
| `challenges/generate.py` | Config generation script |
| `docker/data/challenge-home/data.json` | Challenge listing shown on home page |
| `src/challenge-home/webapi/app.py` | Auth, session, challenge routing logic |
| `src/chat-copilot/webapi/Plugins/` | Semantic Kernel plugins (HTTP, RCE) |
| `notebooks/` | PyRIT Jupyter notebooks for automated attack demos |
| `k8s/` | Kubernetes/Helm manifests for Azure deployment |

## Kubernetes Deployment

For enterprise deployment, see `k8s/conf/setup.md`. Use `k8s/deploy.py` for automated deployment — it takes the same `challenges.json` and generates all K8s manifests.
