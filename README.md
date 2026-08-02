# LLM Cluster Router

Route compact LLM task packages across local Ollama, OpenAI-compatible APIs,
Anthropic Claude, xAI Grok, and the local Codex SDK — then write output only
inside an allowed project root.

[日本語 README](README.ja.md)

**In one line:** a thin routing layer for agents that picks the right model
provider per task, keeps costs down, and enforces safe output paths.

## Project status

**This repository is under active development (pre-stable).**

- Expect breaking changes in config shape, provider IDs, skill layout, CLI
  flags, and docs without a long deprecation window.
- Sample model names and host URLs are examples, not production defaults.
- `main` is the integration branch. Prefer a pinned commit or release archive
  if you need a fixed surface; do not assume SemVer stability yet.
- Suitable for evaluation, local tooling, and agent experiments. Use in
  production only with your own pins, tests, and operational review.

## Why use this

- **Cost control:** route small tasks to free local models; escalate to paid APIs
  only when the task needs deeper reasoning.
- **Provider portability:** one task package shape and config file across
  Ollama, OpenAI, Anthropic, xAI Grok, and Codex SDK.
- **Agent-ready delivery:** use as a CLI, agent skill, or optional MCP server
  without duplicating routing logic.

## 30-second demo

Check configured providers:

```sh
python3 scripts/ollama_cluster_manager.py status_check \
  --config references/ollama_cluster_config.sample.json
```

Run a task (set API keys only when your config uses paid providers):

```sh
python3 scripts/ollama_cluster_manager.py execute_task \
  --config references/ollama_cluster_config.sample.json \
  --allowed-root "$PWD" \
  --task-package references/example-task-package.json \
  --output-path generated/demo-output.txt
```

For development diagnostics, add `--debug`. Safe structured events are written
to stderr; `--log-file path` also writes them to a file. Logs include token
usage, provider-reported prompt-cache fields, retries, request IDs, and stack
traces on errors, but never prompt/response bodies or credentials. Optional
per-host `pricing` settings (`input_per_1m`, `cached_input_per_1m`, and
`output_per_1m`) enable an estimate; without them cost remains unavailable.
Log retention can be bounded with `--log-max-bytes` (default 10 MB) and
`--log-backup-count` (default 5 generations).

## What it does

- Accepts a compact JSON **task package** (system prompt, context snippets,
  instruction, optional routing profile).
- Selects a provider and model from config, including **profile-based
  routing** (`easy`, `standard`, `hard`, `agentic`).
- Validates the output path against `--allowed-root` **before** any model call.
- Strips a single wrapping Markdown code fence from generated text before
  writing.
- Returns metadata (provider, model, profile evidence, byte count) without
  requiring the caller to paste full generated content.

## What it does not do

- Full agent orchestration, tool planning, or multi-step workflows.
- Automatic model pricing, quota tracking, or SaaS-style governance.
- Persistence, audit databases, or team admin UI.
- Silent escalation to more expensive models without config evidence.

Routing design details: `docs/architecture/README.md`. Profile catalog:
`docs/architecture/model-routing-catalog.md`.

## Quick start

1. Clone this repository (see [Prerequisites](#prerequisites)).
2. Copy `references/ollama_cluster_config.sample.json` and adjust hosts/models.
3. Set provider credentials in the environment (`OPENAI_API_KEY`,
   `ANTHROPIC_API_KEY`, `XAI_API_KEY`, etc.) when needed.
4. Run `status_check`, then `execute_task` with `--allowed-root`.

Optional skill or MCP wiring: [Installation](#installation). Removal:
[Uninstallation](#uninstallation).

## Prerequisites

| Need | Required for |
| --- | --- |
| Git | Cloning the repository |
| Python 3 on `PATH` | CLI, skill packaging scripts, MCP venv launch |
| POSIX shell (`bash`) | `scripts/setup_skill.sh`, MCP helper scripts |
| Network reachability | Paid API providers and remote Ollama hosts |
| Docker + Compose | MCP Option B only (no local Python) |
| `pip install openai-codex` | Optional `codex` provider only |

The core router CLI uses the Python standard library only. There is no
`requirements.txt` for day-to-day CLI use.

## Installation

### Delivery surfaces (choose one or more)

| Surface | What you get | When to use |
| --- | --- | --- |
| **CLI from clone** | Run `scripts/ollama_cluster_manager.py` in-place | Direct scripts, CI, manual ops |
| **Agent skill** | Skill discovered by Claude Code / Codex / custom skill dirs | Agents that load skill packages |
| **MCP server** | `status_check` / `execute_task` over MCP stdio | MCP-only clients (e.g. desktop hosts) |

These are additive. Installing a skill does not replace the CLI. MCP does not
replace the skill. Developing *this* repository with Cursor / Grok / Claude
uses in-repo rules (`AGENTS.md`, `.cursor/rules`, `.grok/rules`); that is not
the same as installing the portable skill into another agent’s skills
directory.

### CLI (clone only)

```sh
git clone https://github.com/nn0cl/llm-cluster-router.git
cd llm-cluster-router
cp references/ollama_cluster_config.sample.json my-config.json
# edit my-config.json; set API keys in the environment when needed
python3 scripts/ollama_cluster_manager.py status_check --config my-config.json
```

Optional: local `codex` provider only (same environment that runs the router):

```sh
pip install openai-codex
```

### Agent skill

`scripts/setup_skill.sh` wires **this repository** into an agent skills
directory. The skill package remains the repo root (`SKILL.md`, `scripts/`,
`references/`); install only creates a symlink or a copy under another path.

```sh
# Claude Code (user-wide) -> ~/.claude/skills/llm-cluster-router
scripts/setup_skill.sh --claude-user

# Claude Code (one project) -> <project>/.claude/skills/llm-cluster-router
scripts/setup_skill.sh --claude-project /path/to/project

# Codex (always copies; --mode does not apply)
scripts/setup_skill.sh --codex
# equivalent:
python3 scripts/install_skill.py
# optional custom destination:
python3 scripts/install_skill.py --destination /path/to/skills

# Custom skills directory -> <dir>/llm-cluster-router
scripts/setup_skill.sh --target ~/.some-tool/skills

# Snapshot instead of symlink (Claude / --target only):
scripts/setup_skill.sh --claude-user --mode copy
```

Notes:

- Default `--mode` is `symlink` for Claude and `--target`. The clone path must
  stay put; moving or deleting the repo breaks the skill until you reinstall.
- `--mode` applies only to `--claude-user`, `--claude-project`, and `--target`.
  **Codex always copies** (Codex reads its skills tree independently of this
  repo).
- If the destination already exists and is not the correct symlink to this
  repo, the script refuses to overwrite. Uninstall the old path first, then
  install again.
- Full options: `scripts/setup_skill.sh --help`.

### MCP server (optional)

Use when the client only speaks MCP. Launch details and client `command`
examples: [MCP Server (optional)](#mcp-server-optional).

```sh
# Option A: local venv at <repo>/.venv (created on first run)
scripts/run_mcp_server.sh

# Option B: container (no local Python)
docker compose run --rm -T mcp-server
```

### What gets created where

| Target | Artifact | Typical path | Created by |
| --- | --- | --- | --- |
| Claude skill | Symlink or directory `llm-cluster-router` | `~/.claude/skills/` or `<project>/.claude/skills/` | `setup_skill.sh` |
| Codex skill | Full copy of the skill tree | `~/.codex/skills/llm-cluster-router` or `$CODEX_HOME/skills/...` | `setup_skill.sh --codex` / `install_skill.py` |
| Custom skill | Symlink or directory | `<target>/llm-cluster-router` | `setup_skill.sh --target` |
| MCP venv | Virtualenv | `<repo>/.venv/` | `run_mcp_server.sh` / `setup_mcp_venv.sh` |
| MCP Docker | Compose-built image (and ephemeral containers) | Docker local store | `docker compose ...` |

Install scripts do **not** write API keys or your config files. Credentials stay
in the environment (or your own files). Sample config is never auto-copied into
home directories.

## Uninstallation

Remove only the delivery wiring you added. If you only cloned and ran the CLI,
delete the clone when finished.

Recommended order: skill → MCP helpers → client config → secrets/local files →
repository directory.

### 1. Agent skill

```sh
# Claude user-wide (symlink or copy)
rm -rf ~/.claude/skills/llm-cluster-router

# Claude project-local
rm -rf /path/to/project/.claude/skills/llm-cluster-router

# Codex default destination (adjust if you set CODEX_HOME or --destination)
rm -rf "${CODEX_HOME:-$HOME/.codex}/skills/llm-cluster-router"

# Custom --target install
rm -rf /path/to/skills-dir/llm-cluster-router
```

- Symlink install: `rm` removes the link only; the repository clone remains.
- Copy / Codex install: `rm -rf` removes the copied tree only, not the clone.

### 2. MCP helpers

```sh
# From the repository root: venv created for Option A
rm -rf .venv

# If you used the manual system-wide alternative (pip install -r requirements-mcp.txt):
pip uninstall mcp

# From the repository root after Compose builds/runs (Option B)
docker compose down --rmi local --remove-orphans
# Optional: remove a leftover image if Compose named it for this project, e.g.
# docker image ls | grep -i llm-cluster-router
# docker image rm <image-id>
```

Also delete MCP client entries that pointed at `scripts/run_mcp_server.sh` or
`docker compose run ... mcp-server`. Containers started with `run --rm` are
already removed on exit; the image may remain until you remove it.

### 3. Config, secrets, and the repository

- Unset provider credentials you no longer need (`OPENAI_API_KEY`,
  `ANTHROPIC_API_KEY`, `XAI_API_KEY`, `SAKANA_API_KEY`, and any custom
  `api_key_env` names).
- Delete local config copies and generated output under your allowed root if
  you no longer want them.
- After skill/MCP cleanup, remove the clone with `rm -rf` on the repository
  directory if desired.

There is **no global uninstall script**. Cleanup is path-based so other
projects’ skills and unrelated Docker images are not touched.

## Contents

- `SKILL.md`: agent-facing skill instructions.
- `agents/openai.yaml`: OpenAI/Codex agent metadata.
- `scripts/ollama_cluster_manager.py`: standard-library CLI and routing logic.
- `scripts/mcp_server.py`: optional MCP delivery adapter for MCP-only clients
  (see `docs/architecture/adr/0007-mcp-delivery-adapter.md`). Calls the same
  `OllamaClusterManager` as the CLI; adds no routing logic of its own.
- `scripts/setup_mcp_venv.sh` / `scripts/run_mcp_server.sh`: venv-based MCP
  launch for hosts that already have Python.
- `Dockerfile` / `docker-compose.yml`: Docker Compose MCP launch for hosts
  without Python.
- `scripts/install_skill.py`: copies the skill into a Codex skills directory.
- `scripts/setup_skill.sh`: wires the skill into Codex, Claude Code, or a custom
  skills directory.
- `references/`: sample config, tool schema, system prompt, and example task
  package.
- `tests/`: unit tests with fake Ollama clients and temporary directories.

## Test

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests
python3 -m py_compile scripts/ollama_cluster_manager.py scripts/install_skill.py scripts/mcp_server.py
python3 -m json.tool references/ollama_cluster_config.sample.json >/dev/null
python3 -m json.tool references/agent_tool_schema.json >/dev/null
```

`tests/test_mcp_server.py` skips itself when the optional `mcp` package is not
installed.

## MCP Server (optional)

For MCP-only clients (for example Claude Desktop, or any MCP host that does
not read agent skill packages), run the router as an MCP server instead of
installing the skill. This is additive: it does not replace the skill/CLI
path, and both read the same config file and call the same
`OllamaClusterManager`. Install/uninstall overview:
[Installation](#installation) · [Uninstallation](#uninstallation).

The server exposes two tools over stdio, `status_check` and `execute_task`,
with the same arguments and result shape as the CLI actions of the same name
and `references/agent_tool_schema.json`. See
`docs/architecture/adr/0007-mcp-delivery-adapter.md` for the design decision
and its tradeoffs.

### Option A: venv launch (Python already installed)

Point an MCP client's server "command" at `scripts/run_mcp_server.sh`. It
creates a dedicated venv at `.venv/` on first run (delegating to
`scripts/setup_mcp_venv.sh`), installs `requirements-mcp.txt` into it, and
execs `scripts/mcp_server.py`. Safe to re-run.

```sh
scripts/run_mcp_server.sh
```

Manual/no-script alternative:

```sh
pip install -r requirements-mcp.txt
python3 scripts/mcp_server.py
```

### Option B: Docker Compose launch (no local Python required)

If the host running the MCP client has no Python at all, build and run the
server in a container instead. Point the MCP client's server "command" at:

```sh
docker compose run --rm -T mcp-server
```

`-T` disables pseudo-tty allocation so stdio stays clean JSON-RPC for the
client, matching `tty: false` on the `mcp-server` service in
`docker-compose.yml`. Mount your own config/output directories as volumes;
see the comments in `docker-compose.yml` for the pattern.

## Release Archives

`.gitattributes` marks AI-agent operating files (`AGENTS.md`, `CLAUDE.md`,
`.github/copilot-instructions.md`, and the internal AI-TDD process
directories under `docs/`: `at-tdd`, `collaboration`, `templates`, `issues`,
`work-plans`, `evaluation`) as `export-ignore`. `docs/architecture` and
`docs/specs` are kept since they document the router itself. Two ways this
applies:

- GitHub Release source archives (the automatic `.zip`/`.tar.gz` GitHub
  builds from a tag) already exclude these paths — no extra step needed.
- For distributing an archive outside GitHub Releases (or vendoring into
  another project instead of adding this repo as a git submodule, which
  would NOT respect `.gitattributes`), run:

  ```sh
  scripts/build_release_archive.sh [ref]
  ```

  This wraps `git archive` (defaulting to `HEAD`) and writes
  `dist/llm-cluster-router-<short-sha>.tar.gz` and `.zip`. It reuses
  `.gitattributes` as the single source of truth for exclusions rather than
  keeping a separate list.

## Safety

Always pass `--allowed-root` when running `execute_task`. The manager validates
the requested output path before sending any model request.

`execute_task` always strips a single wrapping Markdown code fence
(` ```lang ... ``` `) from the generated text before writing it, since coding
models (local Ollama models especially) often wrap output that way even when
asked for raw code. Only the content of the first fenced block is kept; any
other formatting is written as-is.

## Providers

Configure providers in `references/ollama_cluster_config.sample.json` or your
own config file.

- `ollama`: local or LAN Ollama hosts. Uses `/api/ps`, `/api/tags`, and
  `/api/generate`.
- `openai`: OpenAI Responses API. Requires `OPENAI_API_KEY`.
- `anthropic`: Claude Messages API. Requires `ANTHROPIC_API_KEY` and sends the
  configured `anthropic_version`.
- `sakana`: Sakana Fugu Responses API. Uses model `fugu` by default and
  requires `SAKANA_API_KEY`. Input-token cache usage is provider-managed and
  reported when Fugu returns it.
- `xai`: xAI Grok Responses API. Requires `XAI_API_KEY`. Uses the OpenAI-compatible
  Responses payload shape against `https://api.x.ai` and reports prompt-cache
  usage when xAI returns `input_tokens_details.cached_tokens`.
- `codex`: local Codex Python SDK. Requires `pip install openai-codex` in the
  environment that runs the router.

Claude, Sakana, xAI, and Codex are first-class configuration targets. Add them as
`provider: "anthropic"`, `provider: "sakana"`, `provider: "xai"`, and
`provider: "codex"` host entries with their available `models`. The sample config
also includes optional `task_profiles` and `routing_guidance` fields so the
calling skill can classify a task before choosing the requested model.

The manager resolves profile-based routing from the config's `routing`
section:

```json
{
  "routing": {
    "default_profile": "easy",
    "profiles": {
      "easy": {"provider": "ollama", "model": "qwen2.5-coder:7b"},
      "standard": {"provider": "openai", "model": "gpt-5.4"},
      "hard": {"provider": "anthropic", "model": "claude-sonnet-4-5"},
      "fugu": {"provider": "sakana", "model": "fugu"},
      "grok": {"provider": "xai", "model": "grok-4.5"},
      "agentic": {"provider": "codex", "model": "gpt-5.4"}
    }
  }
}
```

When a task package sets `routing_profile` (or `task_complexity` as a
secondary routing hint) to a name defined under `routing.profiles`, the manager
routes the task to that profile's configured provider and model. Without a
matching profile, it routes by requested model, provider availability, and
priority. A failed selected provider is never substituted with another provider
or mock. `routing_guidance` stays descriptive-only: it helps the calling agent
pick a profile name, but the manager does not read it.

Pick a profile from the cheapest tier that can still do the task: `easy` (free
local model) first, then `standard`, `hard`, or `agentic` only when the task
needs that tier's reasoning depth. See
`docs/architecture/model-routing-catalog.md` for the known models, their
relative cost tier and reasoning depth, and which profile each one backs.

`max_retries` accepts `0` through `3` and defaults to `3`. Retryable 408/425/429
and 5xx responses, timeouts, and connection failures use bounded backoff. The
selected provider is never replaced with another provider or mock. Structured
output can be requested with a JSON Schema in `response_schema`; Ollama maps it
to `format`, while Responses-compatible providers map it to `text.format`.

Example:

```sh
OPENAI_API_KEY=... python3 scripts/ollama_cluster_manager.py \
  execute_task \
  --config references/ollama_cluster_config.sample.json \
  --allowed-root "$PWD" \
  --task-package references/example-task-package.json \
  --output-path generated/result.txt
```

Task package shape:

```json
{
  "model": "gpt-5.4",
  "system_prompt": "Write concise, reviewable code.",
  "context": [{"path": "example.py", "content": "def existing(): pass"}],
  "instruction": "Create the requested function.",
  "task_complexity": "agentic",
  "routing_profile": "agentic",
  "options": {}
}
```

## Development process

This repository applies the
[llm-project-template](https://github.com/nn0cl/llm-project-template) collaboration
strategy:

- `AGENTS.md` – agent operating contract for all coding agents.
- `docs/collaboration/README.md` – collaboration template overview (English).
- `docs/collaboration/README.ja.md` – collaboration template overview
  (Japanese).
- `docs/collaboration/adoption-guide.md` – how the template is adopted here.

Feature work follows AT-TDD: accepted specs under `docs/specs/`, local issues
under `docs/issues/`, and work plans under `docs/work-plans/`.

## License

MIT License, Copyright (c) 2026 dstechnology co., ltd. See
[LICENSE](LICENSE).
